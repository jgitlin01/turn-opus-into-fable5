# Open TODO / [FILL] List — facts you must supply

## Why nothing was auto-filled from the website

The build environment's outbound network policy blocked
`https://freedomwatersystems.com` (HTTP 403 at the egress proxy), so **zero**
business facts could be pulled from the site. Per the build rule — never guess a
business fact — every KB placeholder remains and is listed here. Fill these (or
grant me network access to the site and I'll draft them for your review).

## Knowledge base facts (kb/*.md)

| File | Placeholder |
|------|-------------|
| company-overview.md | Who We Are (company story) |
| company-overview.md | Service Area |
| company-overview.md | Business Hours (+ timezone) |
| company-overview.md | Contact phone + email |
| company-overview.md | What Makes Us Different |
| products-and-services.md | Water Softeners — what it does / who it's for |
| products-and-services.md | Whole-House Filtration |
| products-and-services.md | Reverse Osmosis / Drinking Water Systems |
| products-and-services.md | Well Water Treatment specifics |
| products-and-services.md | City Water Treatment specifics |
| products-and-services.md | Installation & Service Plans |
| city-vs-well-guidance.md | City-water: extra concerns + recommended solutions |
| city-vs-well-guidance.md | Well-water: extra concerns + recommended solutions |
| faqs.md | How a softener works (client-approved wording) |
| faqs.md | Where installed (confirm standard practice) |
| faqs.md | Well water safety/testing stance |
| faqs.md | Installation duration |
| faqs.md | Maintenance requirements |
| faqs.md | Financing (yes/no + terms) |
| faqs.md | Warranty (exact terms) |
| faqs.md | Free water testing / free quote (yes/no + how) |
| must-know-facts.md | Phone, hours, service area, free-quote policy |

## Credentials & IDs (.env.template)

- `TEST_SMS_NUMBER` — your cell for TEST-mode SMS
- `LIVE_SALES_EMAIL`, `LIVE_TECH_EMAIL` — client inboxes (go-live only)
- `SIGNALWIRE_PROJECT_ID`, `SIGNALWIRE_API_TOKEN`
- `RETELL_API_KEY`; `RETELL_AGENT_ID` / `RETELL_KB_ID` (created during Retell setup)
- `RETELL_ELEVENLABS_VOICE_ID` — your chosen voice
- `GHL_API_KEY`, `GHL_LOCATION_ID`, `GHL_PIPELINE_ID` (TEST), `GHL_PIPELINE_STAGE_ID`
- `GHL_CF_WATER_SOURCE_ID`, `GHL_CF_STATE_ID`, `GHL_CF_CALL_OUTCOME_ID`
  (GHL custom-field IDs; list them via `GET https://services.leadconnectorhq.com/locations/{locationId}/customFields` once the API key exists)
- `CALCOM_API_KEY`, `CALCOM_EVENT_TYPE_ID` (TEST event type)
- `SMTP_HOST/PORT/USER/PASS` or SendGrid key
- `COMPANY_PHONE` — number shown to customers in reminder messages
- `N8N_WEBHOOK_BASE_URL` — your n8n instance
- `REDIS_URL` / Redis connection details (required — see architecture.md "Shared store")
- `COMPANY_TIMEZONE` — confirm the client's timezone

## Decisions pending

- Whether T-60/T-15 reminders run in n8n (shipped) or via GHL native appointment
  reminders (preferred for production — see reminders/templates.md).
- The exact whisper-confirm agent script if the "your phone will ring again
  immediately" hand-off wording should change (see docs/architecture.md deviation
  note).
