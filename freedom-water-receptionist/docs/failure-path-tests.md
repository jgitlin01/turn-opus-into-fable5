# Failure-Path Test Plan — proving the caller is never dropped

> **Status: NOT YET RUN.** These tests require the deployed n8n instance plus live
> SignalWire/Retell accounts, none of which were reachable from the build
> environment. Each test below has an exact procedure and pass criteria — run all
> four and record results in the table before any LIVE traffic. The reliability
> requirement they prove: `attempt_live_transfer` / `attempt_tech_transfer`
> ALWAYS return `human_ready` or `no_human` within ~32s, and `no_human` always
> lands the caller in the scheduling/callback branch.

For each test, place a real inbound test call to the Retell number, choose the
Sales path, and give the capture data. The observable pass condition is always the
same: **within ~35s of "let me check who's available," the receptionist comes back
with the "all of our senior agents are on other calls" line and offers
callback/scheduling. The caller is never dropped, never hears dead air >5s, never
hears an error.**

## (a) No agent answers

- Setup: set `SALES_AGENT_NUMBERS` to two real phones; let both ring out without
  answering.
- Expected mechanics: both legs ring for `SPRAY_RING_WINDOW`; no `fws:accepted:*`
  key is written; the poll loop hits its deadline; webhook responds
  `{"transfer_status":"no_human"}`; both legs are hung up by the cleanup step.
- Verify: n8n execution shows Respond no_human at ~30–31s; SignalWire logs show
  both legs `no-answer`/`completed`; caller hears the scheduling offer.

## (b) Agent answers, then hangs up before pressing 1

- Setup: answer one agent phone, listen to the whisper, hang up without pressing 1.
- Expected mechanics: the `<Gather>` never posts Digits=1 (hangup ends the leg);
  no acceptance is recorded; deadline → `no_human`.
- Verify: `fws:status:{session}:*` in Redis shows the leg `completed` early;
  response is still `no_human` at deadline; caller hears the scheduling offer.
- Variant worth one extra run: agent presses a digit OTHER than 1 → whisper-confirm
  returns `<Hangup/>` (Decline path) → same `no_human` outcome.

## (c) Whisper webhook returns 500

- Setup: temporarily deactivate the Whisper Gate webhook path (or point the
  Originate Leg `Url` at a route that returns 500), then run a spray.
- Expected mechanics: SignalWire can't fetch cXML for the answered leg and drops
  that leg; the AGENT leg fails, but the poll loop is independent — no acceptance
  → deadline → `no_human`. The customer's call is with Retell the whole time and
  is unaffected.
- Verify: response `no_human` ≤32s; caller hears the scheduling offer; restore the
  webhook afterwards.

## (d) SignalWire API error

- Setup: break the SignalWire Basic Auth credential in n8n (wrong token), run the
  Sales path.
- Expected mechanics: every Originate Leg call fails; `onError:
  continueRegularOutput` keeps the workflow alive; Collect Legs produces zero
  legs; the loop polls to deadline (or, with zero legs, you may shorten
  `SPRAY_RING_WINDOW` for this test) → `no_human`.
- Verify: no n8n execution failure (nodes show handled errors); response
  `no_human`; caller hears the scheduling offer. Restore the credential.

## (e) Bonus — n8n completely down (tests the Retell-side layer-3 failsafe)

- Setup: deactivate the whole Transfer Orchestrator workflow.
- Expected mechanics: the custom function call times out at Retell's 35s tool
  timeout; the flow's **error/timeout edge** (wired to the same node as
  `no_human`) fires.
- Verify: caller hears the scheduling offer at ~35s. This is the guarantee that no
  n8n failure of ANY kind can orphan the caller.

## Results (fill in)

| Test | Date | Response returned | Time to response | Caller reached scheduling? | Notes |
|------|------|-------------------|------------------|----------------------------|-------|
| (a) no answer | | | | | |
| (b) answer, no press-1 | | | | | |
| (c) whisper 500 | | | | | |
| (d) SignalWire API error | | | | | |
| (e) n8n down | | | | | |
