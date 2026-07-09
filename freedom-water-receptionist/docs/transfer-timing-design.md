# Transfer Timing Design — attempt_live_transfer / attempt_tech_transfer

> **This is the highest-risk piece of the system. Per the build brief, this document
> is the "explain your polling/wait design before coding" deliverable — review it
> before running live tests.** The n8n implementation in
> `n8n/workflows/01-transfer-orchestrator.json` follows this design exactly.

## The problem

Retell calls `attempt_live_transfer` as a synchronous custom function while the
caller waits on hold. n8n must: spray N agent phones, give each answering agent a
whisper + press-1 gate, detect the first acceptance **in real time**, and return a
definitive JSON to Retell — all inside a hard ~32-second ceiling, and it must
return `no_human` on *any* failure rather than hanging or erroring.

## Timing budget

```
t=0s      Retell POSTs to /attempt_live_transfer (caller hears hold/filler speech)
t=0–1s    n8n originates all agent legs in parallel (SignalWire REST, Timeout=30)
t=1–31s   POLL LOOP: every 1s, read Redis key fws:accepted:{sessionId}
            ├─ key present  → respond human_ready immediately (t = press-1 + ≤1s)
            └─ key absent   → if now < deadline, Wait 1s and re-check
t=31s     deadline passes → respond {"transfer_status":"no_human"}
t≈35s     Retell-side function timeout (last-resort failsafe, see layer 3)
```

- `SPRAY_RING_WINDOW=30` (seconds of agent ringing / polling)
- `SPRAY_HARD_TIMEOUT=32` (documented ceiling; the loop deadline is set from
  RING_WINDOW so the response always lands inside it)
- `WHISPER_GATHER_TIMEOUT=12` (seconds an answering agent has to press 1)
- Poll interval 1s → worst-case detection latency after press-1 is ~1s.

Note the interaction: an agent who answers at t=25s only gets ~5s of whisper
before the poll deadline. That's accepted behavior (the caller shouldn't hold
longer than ~30s), but it's tunable: raising `SPRAY_RING_WINDOW` trades caller
hold time for agent pickup margin.

## Why polling, not callbacks-into-the-waiting-execution

n8n cannot signal a running execution from another execution. The two candidate
designs were:

1. **Async/callback**: respond to Retell immediately, have whisper-confirm call
   Retell back. Rejected — Retell custom functions are request/response; the agent
   flow branches on the function's return value.
2. **Poll a shared store** (chosen): the whisper-confirm execution writes
   `fws:accepted:{sessionId}` to Redis; the attempt_live_transfer execution polls
   it. Simple, observable, and the failure mode of every part degrades to
   `no_human`, never to a hang.

**Why Redis and not n8n static data**: n8n loads workflow static data at execution
start and persists it at execution end. The polling execution would read a
30-second-old snapshot forever and *never* observe the whisper-confirm write.
Static data also gets clobbered by concurrent executions. This is exactly the kind
of silent failure the brief warns about, so the store is Redis (`fws:accepted:*`,
TTL 180s — self-cleaning, no session leaks between calls).

**Race between two agents pressing 1 near-simultaneously**: last write wins in the
store, and the poller reads whichever value is present when it wakes. The
non-winning agent's leg is hung up by the "hang up other legs" step, and if the
winning agent's leg already played its confirmation, both agents heard consistent
messaging ("your phone will ring with the customer") but only the recorded winner
receives the warm transfer. For a stricter guarantee, swap the Redis `SET` for
`SET NX` (first-writer-wins) — noted in the workflow as an optional hardening step.

## Session correlation

`sessionId = spray_{retell_call_id}_{epoch_ms}` is generated at spray start and
threaded through everything as a query parameter:

- outbound leg URL: `/whisper-gate?session={sessionId}`
- gather action: `/whisper-confirm?session={sessionId}`
- status callback: `/spray-status?session={sessionId}`
- store key: `fws:accepted:{sessionId}`

So concurrent inbound calls cannot cross-contaminate: each spray polls only its
own key.

## The three safety guarantees (from the reference pattern) and where each lives

1. **Hard ceiling — Retell is never left hanging.**
   - Layer 1: the poll loop's deadline is computed once
     (`Date.now() + SPRAY_RING_WINDOW*1000`) and checked before every wait; when it
     passes, the workflow responds `no_human` *before* doing cleanup hangups.
   - Layer 2: response-first ordering — on success the workflow responds
     `human_ready` first, *then* hangs up the losing legs, so cleanup latency never
     delays the caller.
   - Layer 3: the Retell tool is configured with `timeout_ms: 35000`, and the
     conversation flow's function node routes its **error/timeout edge to the same
     path as `no_human`** (scheduling branch). Even if n8n dies mid-execution,
     the caller flows to scheduling at t≈35s. This is the true Promise.race
     equivalent — it lives on the Retell side, outside n8n, so no n8n failure can
     defeat it.

2. **Any error → `no_human`, never an exception.**
   Every SignalWire HTTP node and Redis node in the orchestrator is set to
   `onError: continueRegularOutput`. Concretely: if originating legs fails (bad
   creds, SignalWire outage), zero legs are created, the poll loop finds nothing,
   and the deadline path returns `no_human`. If Redis is down, every poll read
   comes back empty → `no_human`. If `SALES_AGENT_NUMBERS` is empty/missing, the
   init node sets `deadline=0` → immediate `no_human`. If the whisper webhook 500s,
   the agent leg fails but the poller is unaffected → `no_human` at deadline.

3. **`no_human` routes straight to scheduling — the caller is never orphaned.**
   Enforced in the Retell conversation flow: the function node has exactly three
   outbound edges — `transfer_status == "human_ready"` → warm transfer node;
   `transfer_status == "no_human"` → scheduling script; error/timeout → the same
   scheduling script. There is no edge on which the call can end or stall.

## attempt_tech_transfer

Identical machinery, same webhook chain in the same workflow, with the spray list
replaced by the single office number `TECH_OFFICE_NUMBER` (+17027509800) and
session prefix `tech_`. Same guarantees; its `no_human` edge routes to the
"support team will reach out" script + `send_notification_email` instead of
scheduling.

## What must be validated against the live stack before shipping

(per the brief: the pattern is correct, the bindings need live confirmation)

- [ ] SignalWire LaML REST create-call params (`Url`, `StatusCallback`, `Timeout`)
      against the jaggededgemarketing space — the workflow uses the
      Twilio-compatible `/api/laml/2010-04-01/.../Calls.json` surface.
- [ ] Redis node read latency under the 1s poll (should be ms-level).
- [ ] Retell custom-function request envelope: the init nodes accept both
      `body.args.*` (current envelope) and flat `body.*`; confirm against a live
      Retell call and delete the fallback if unneeded.
- [ ] Retell warm-transfer arrival time after the whisper leg hangs up (target
      ≤3s; if agents find the gap confusing, tune the whisper confirmation script).
- [ ] The four failure-path tests in `failure-path-tests.md`, each proving the
      caller lands in scheduling.
