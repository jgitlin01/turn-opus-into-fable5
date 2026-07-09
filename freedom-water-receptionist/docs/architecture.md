# Freedom Water Systems — AI Receptionist Architecture

## Core principle (prevents dropped calls)

The customer's inbound call **never leaves Retell's control until a human agent is
confirmed live**. There is no blind transfer into a bridge.

```
Caller ──► Retell agent (stays on the line, hold/filler messaging)
                │
                │ custom function: attempt_live_transfer (POST, ≤32s hard ceiling)
                ▼
            n8n Transfer Orchestrator
                │  originates SEPARATE outbound legs to all sales agents
                ▼
            SignalWire REST  ──►  agent phones ring
                │                   │ answered leg fetches /whisper-gate
                │                   ▼
                │              "New Freedom Water Systems lead. Press 1 to accept."
                │                   │ agent presses 1 → /whisper-confirm
                │                   ▼
                │              acceptance recorded in shared store (Redis)
                ▼
            n8n polls the store (1s interval, 30s window)
                │
     ┌──────────┴───────────────────────────────┐
     ▼                                          ▼
 {"transfer_status":"human_ready",         {"transfer_status":"no_human"}
  "agent_call_sid":"...",                       │
  "transfer_number":"+1..."}                    ▼
     │                                  Retell STILL HAS THE CALLER →
     ▼                                  scheduling / callback branch
 Retell native WARM TRANSFER
 to the confirmed agent number
```

## Validated constraints (do not re-litigate)

- SignalWire spray + whisper playback + press-1 digit capture all work in cXML.
- Pure bin-to-bin BRIDGE after press-1 collapses the call ("carrier cannot complete
  this call"). Bridging MUST be Retell's native warm transfer to a confirmed leg,
  NOT chained bins.
- SignalWire `<Dial action>` fires only AFTER both legs disconnect — unusable for
  real-time bridge decisions. We use REST call control + status callbacks instead.

## One deliberate deviation from the original spec (read this)

The original spec said `/whisper-confirm` should return an **empty
`<Response></Response>` to HOLD the agent leg live** for transfer. Two problems:

1. In cXML (as in TwiML), an empty `<Response/>` **ends the document and hangs up
   the leg** — it does not hold it. Holding would require `<Pause>`/hold audio.
2. More fundamentally: Retell's native warm transfer works by **dialing a phone
   number**. It cannot attach to an existing SignalWire leg. If the agent's phone
   were still occupied by the spray leg when Retell dials it, the transfer call
   would hit busy/voicemail and fail.

So the shipped behavior on press-1 is:

- Record the acceptance in the shared store (call SID + agent number).
- Tell the agent: *"Great — connecting the customer now. This call will end and
  your phone will ring again immediately with the customer live."* then `<Hangup/>`,
  **freeing the agent's line** so Retell's warm-transfer call rings straight through.
- n8n returns `human_ready` + `transfer_number`; Retell warm-transfers (with its
  human-detection enabled) to that number within ~1–2 seconds.

The three safety guarantees from the reference pattern are preserved exactly
(see `transfer-timing-design.md`). If, in live testing, the ~2s gap between the
whisper leg ending and Retell's transfer call arriving proves problematic, the
fallback design is to keep the whisper leg alive with `<Pause length="45"/>` and
have Retell transfer to a SignalWire conference instead — but that reintroduces
bridge complexity the earlier testing ruled against, so it is not the default.

## Components

| # | Component | Type | Endpoint / trigger |
|---|-----------|------|--------------------|
| 1 | Whisper gate | n8n webhook (GET+POST) | `{BASE}/whisper-gate` → cXML `<Gather>` |
| 2 | Whisper confirm | n8n webhook (POST) | `{BASE}/whisper-confirm` → records press-1 |
| 3 | Spray status | n8n webhook (POST) | `{BASE}/spray-status` (StatusCallback sink) |
| 4 | attempt_live_transfer | n8n webhook (Retell fn) | `{BASE}/attempt_live_transfer` |
| 5 | attempt_tech_transfer | n8n webhook (Retell fn) | `{BASE}/attempt_tech_transfer` |
| 6 | schedule_callback | n8n webhook (Retell fn) | `{BASE}/schedule_callback` |
| 7 | get_availability | n8n webhook (Retell fn) | `{BASE}/get_availability` (Cal.com) |
| 8 | book_appointment | n8n webhook (Retell fn) | `{BASE}/book_appointment` (Cal.com) |
| 9 | Reminder Engine | n8n webhook (internal) | `{BASE}/reminder-engine` |
| 10 | send_notification_email | n8n webhook | `{BASE}/send_notification_email` (SAS format) |
| 11 | Post-Call Sync | n8n webhook | `{BASE}/post_call_sync` (Retell `call_analyzed`) |
| 12 | Retell agent | Conversation Flow | greeting → routing → capture → branches |

Components 1–5 live in one n8n workflow (`01-transfer-orchestrator.json`) so they
share context; 6–8 in `02-scheduling.json`; 9 in `03-reminder-engine.json`; 10 in
`04-notification-email.json`; 11 in `05-post-call-sync.json`.

## Shared store

The acceptance handshake ("which agent pressed 1?") crosses two independent n8n
executions, so it needs an external store. **n8n workflow static data cannot do
this**: static data is loaded at execution start and saved at execution end, so a
30-second polling execution would never see a write made by the whisper-confirm
execution. The build uses **Redis** (n8n's built-in Redis node) with keys
`fws:accepted:{sessionId}`, TTL 180s. A free Upstash/managed Redis or a Redis
container next to n8n both work. See `deployment.md`.

## Safety requirement

A single env var `NOTIFICATION_MODE` gates ALL outbound customer/client comms:

- `TEST` (default): every email goes ONLY to `TEST_EMAIL`
  (jeff@jaggededgemarketing.com) and every SMS ONLY to `TEST_SMS_NUMBER`.
- `LIVE`: real destinations (`LIVE_SALES_EMAIL`, `LIVE_TECH_EMAIL`, caller's own
  email/phone for reminders).

The gate is applied inside the Code node of every sending workflow — there is no
path to an email/SMS send that bypasses it. Use a TEST GoHighLevel pipeline and a
TEST Cal.com event type during build (`GHL_PIPELINE_ID`, `CALCOM_EVENT_TYPE_ID`).
