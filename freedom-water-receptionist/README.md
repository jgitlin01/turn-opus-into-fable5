# Freedom Water Systems — AI Phone Receptionist

Production AI receptionist: **Retell** (voice agent) + **n8n** (orchestration) +
**SignalWire** (agent spray / whisper / SMS) + **GoHighLevel** (CRM) + **Cal.com**
(booking). The caller never leaves Retell's control until a human agent has
pressed 1 to accept; on any failure the caller flows to callback/scheduling —
never dropped.

## Repository layout

| Path | Contents |
|------|----------|
| `docs/architecture.md` | Core no-dropped-calls architecture + one documented deviation from the original spec (read it) |
| `docs/transfer-timing-design.md` | **The polling/wait design for the transfer attempt — the highest-risk piece; review before live tests** |
| `docs/deployment.md` | Import order, credentials, per-component validation curls |
| `docs/failure-path-tests.md` | The (a)–(e) never-drop-the-caller test plan (to run against the live stack) |
| `docs/todo-fill-list.md` | Every business fact & credential still needed from you |
| `n8n/workflows/*.json` | Five importable n8n workflows (all 11 webhook endpoints) |
| `retell/global-prompt.md` | Agent persona + verbatim anti-hallucination block |
| `retell/conversation-flow.md` | Full node script with exact spoken lines |
| `retell/custom-functions/*.json` | The six custom-function schemas + response mappings + edge wiring notes |
| `retell/agent-config.json` | Agent-level API payload (validate against current Retell API) |
| `kb/*.md` | Five KB documents ([FILL]s pending) + KB setup/validation guide |
| `email/sas-flex-template.html` | SAS Flex notification email reference template |
| `reminders/templates.md` | The four reminder templates + scheduling notes |
| `.env.template` | Every env var, fill-in-the-blanks |

## Safety model

While `NOTIFICATION_MODE=TEST` (default), **every** email goes only to
`TEST_EMAIL` and **every** SMS only to `TEST_SMS_NUMBER` — nothing reaches the
client or real customers. The gate lives inside the Code node of each sending
workflow; there is no send path around it. Use the TEST GHL pipeline and TEST
Cal.com event type until go-live.

## Flipping TEST → LIVE

1. Fill `LIVE_SALES_EMAIL` and `LIVE_TECH_EMAIL`.
2. Confirm `SMS_FROM_NUMBER` and `COMPANY_PHONE` are real, **A2P-registered**
   numbers (unregistered senders fail silently with US carriers).
3. Point `SIGNALWIRE_INBOUND_NUMBER` at the client's real inbound number.
4. Swap `GHL_PIPELINE_ID` / `GHL_PIPELINE_STAGE_ID` / `CALCOM_EVENT_TYPE_ID` from
   TEST to production values.
5. Re-run the failure-path tests (`docs/failure-path-tests.md`) and the six KB
   validation calls (`kb/README-kb-setup.md`).
6. Set `NOTIFICATION_MODE=LIVE`. This single switch starts sending to real
   customers/clients — verify everything above FIRST.

## Adding a sales agent

Append the E.164 number to `SALES_AGENT_NUMBERS` (comma-separated). No code
change — the spray reads the list at call time. Restart n8n if your deployment
caches env vars.

## Tuning the whisper / spray

- Agents need more time to press 1 → raise `WHISPER_GATHER_TIMEOUT`.
- Callers waiting too long before the scheduling offer → lower `SPRAY_RING_WINDOW`.
- Keep `SPRAY_HARD_TIMEOUT ≥ SPRAY_RING_WINDOW + 2`; the Retell tool timeout
  (35s) must stay above both.

## Reminders

Confirmation fires immediately; T-60 and T-15 email+SMS fire off the
`appointment_time` set by `schedule_callback` or `book_appointment`; past-due
reminders are skipped automatically. Copy lives in `reminders/templates.md` and in
the Reminder Engine's Code node — keep in sync. For production, GHL's native
appointment reminders are the preferred replacement for the T-60/T-15 branch.

## If custom fields won't write to GHL

The native n8n HighLevel node silently drops custom fields, so **all GHL writes
here already go through the raw v2 HTTP API** using the `GHL_CF_*_ID` env values.
If a custom field is empty in GHL, check those IDs first
(`GET /locations/{locationId}/customFields`), then the execution log — the
Post-Call Sync workflow logs "GHL upsert OK/FAILED" per call.

## Build status

- ✅ All workflows/configs/templates written and JSON-validated.
- ⬜ Not yet deployed (no Synta MCP / n8n access from the build environment) — follow `docs/deployment.md`.
- ⬜ KB `[FILL]`s pending (website unreachable from build environment) — `docs/todo-fill-list.md`.
- ⬜ Failure-path tests (a)–(e) pending live stack.
- ⬜ KB validation calls 1–6 pending live agent.
