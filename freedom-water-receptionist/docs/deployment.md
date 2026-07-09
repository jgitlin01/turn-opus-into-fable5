# Deployment Guide

> The Synta MCP server was not available in the build environment, so the n8n
> workflows are delivered as **importable JSON** instead of being deployed
> directly. Import order and validation steps below mirror the build brief's
> build order.

## 0. Prerequisites

- Self-hosted n8n (or n8n Cloud — see the Variables note below) reachable via HTTPS.
- A Redis instance reachable from n8n (required — see `.env.template` §9).
- All env vars from `.env.template` set on the n8n process.
  - **n8n Cloud**: `$env` is not available. Recreate each value as an n8n
    **Variable** and replace `$env.X` with `$vars.X` throughout the workflows
    (a global find/replace on the JSON before import is fine).
  - **Self-hosted**: if Code nodes can't read `$env`, ensure
    `N8N_BLOCK_ENV_ACCESS_IN_NODE` is not set to `true`.

## 1. Create n8n credentials (names must match, or re-pick after import)

| Credential name | Type | Contents |
|---|---|---|
| `FWS Redis` | Redis | host/port/password of the shared store |
| `SignalWire REST (ProjectID/Token)` | HTTP Basic Auth | user = SIGNALWIRE_PROJECT_ID, password = SIGNALWIRE_API_TOKEN |
| `GHL v2 API (Authorization: Bearer ...)` | HTTP Header Auth | name `Authorization`, value `Bearer <GHL_API_KEY>` |
| `Cal.com v2 (Authorization: Bearer ...)` | HTTP Header Auth | name `Authorization`, value `Bearer <CALCOM_API_KEY>` |
| `FWS SMTP` | SMTP | SMTP_HOST/PORT/USER/PASS |

The workflow JSONs reference these with `REPLACE_*_CREDENTIAL_ID` ids — after
import, open each red node once and select the matching credential.

## 2. Import workflows (this order), validate each before the next

### 2.1 `01-transfer-orchestrator.json`
Activate, then validate with curl (replace BASE):

```bash
# whisper-gate returns application/xml with the Gather block
curl -s "$BASE/whisper-gate?session=testsess" | grep -q "Press 1 to accept" && echo XML-OK

# whisper-confirm records a press-1 and returns the accept XML
curl -s -X POST "$BASE/whisper-confirm?session=testsess" \
  -d "Digits=1&CallSid=CAtest123&To=%2B12392694638" | grep -q "Hangup" && echo CONFIRM-OK

# the store now holds the acceptance (check in redis-cli):
#   GET fws:accepted:testsess   -> {"callSid":"CAtest123","number":"+12392694638"}

# attempt_live_transfer returns definitive JSON (with real SignalWire creds this
# rings the agents; without them it must return no_human after ~30s — that IS the pass)
time curl -s -X POST "$BASE/attempt_live_transfer" \
  -H 'Content-Type: application/json' \
  -d '{"call":{"call_id":"validation1"},"args":{"first_name":"Test","phone_number":"+15550001111"}}'
```

Pass criteria: XML content-type on the first two; JSON with `transfer_status` on
the third; total time ≤ 32s in every case.

### 2.2 `02-scheduling.json`
Requires GHL + Cal.com credentials (TEST pipeline + TEST event type).

```bash
curl -s -X POST "$BASE/get_availability" -H 'Content-Type: application/json' \
  -d '{"args":{"timezone":"Pacific"}}'
# expect slot_today/slot_tomorrow (+ ISO twins) or status:"no_slots"

curl -s -X POST "$BASE/schedule_callback" -H 'Content-Type: application/json' \
  -d '{"args":{"first_name":"Test","last_name":"Caller","email":"test@example.com","phone_number":"+15550001111","city":"Las Vegas","state":"NV","water_source":"Private Well","timezone":"Pacific"}}'
# expect {"status":"scheduled","callback_time":...}; verify TEST-pipeline contact+task in GHL

curl -s -X POST "$BASE/book_appointment" -H 'Content-Type: application/json' \
  -d '{"args":{"chosen_slot_iso":"<slot_today_iso from above>","timezone":"Pacific","first_name":"Test","phone_number":"+15550001111","email":"test@example.com"}}'
# expect {"status":"booked",...}; verify booking on the TEST Cal.com event type
```

### 2.3 `03-reminder-engine.json`
Activate (Wait-until nodes require an active workflow). Trigger with an
appointment ~20 minutes out and confirm: immediate confirmation email+SMS arrive
at **TEST_EMAIL/TEST_SMS_NUMBER only**, T-15 arrives on time, T-60 is skipped
(it's in the past).

### 2.4 `04-notification-email.json`
```bash
curl -s -X POST "$BASE/send_notification_email" -H 'Content-Type: application/json' \
  -d '{"first_name":"Test","last_name":"Caller","email":"test@example.com","phone_number":"+15550001111","city":"Las Vegas","state":"NV","water_source":"City Water","call_type":"Tech Support","transfer_status":"no_human"}'
```
Verify the email lands at TEST_EMAIL and matches the SAS layout
(`../email/sas-flex-template.html`) row-for-row.

### 2.5 `05-post-call-sync.json`
Point the Retell agent's webhook at `{BASE}/post_call_sync`, make a test call, and
verify: GHL contact upserted **including custom fields** (check the execution log
for "GHL upsert OK"), note added with transcript/recording, SAS summary email
received. If custom fields are missing, the write is going through — the workflow
already uses the raw GHL v2 HTTP API, so check the `GHL_CF_*_ID` values.

## 3. Retell setup

1. Create the KB per `../kb/README-kb-setup.md` (only after `[FILL]`s are resolved).
2. Create the Conversation Flow per `../retell/conversation-flow.md`, global prompt
   from `../retell/global-prompt.md`.
3. Add the six custom functions from `../retell/custom-functions/*.json`
   (substitute `{{N8N_WEBHOOK_BASE_URL}}`; wire the `response_variables` and the
   error/timeout edges exactly as each file's `_notes` describes).
4. Create the agent per `../retell/agent-config.json` (**validate field names
   against the current Retell API reference** — flagged inside the file), attach
   the ElevenLabs voice and the KB, set the webhook URL.
5. Point the SignalWire inbound number at Retell (SIP trunk / number import per
   Retell's telephony docs).

## 4. Failure-path proof

Run all four tests in `failure-path-tests.md` and attach the results before
flipping anything toward LIVE.

## Known deltas to verify against live accounts (do not skip)

- Cal.com v2 `slots`/`bookings` payload shapes (`cal-api-version` headers pinned
  in the nodes; the Pick Two Slots code tolerates both `{start}` and raw-string
  slot arrays, but confirm on a real event type).
- GHL v2 endpoints: `POST /contacts/upsert`, `POST /opportunities/`,
  `POST /contacts/{id}/tasks`, `POST /contacts/{id}/notes` with header
  `Version: 2021-07-28` — confirm your Private Integration token has the
  contacts/opportunities/tasks/notes scopes.
- Retell custom-function request envelope (`body.args` vs flat) — init/prep nodes
  accept both; confirm and simplify.
- SignalWire LaML REST create-call: confirm the `/api/laml/2010-04-01` surface is
  enabled on the space (it's the Twilio-compatible API).
