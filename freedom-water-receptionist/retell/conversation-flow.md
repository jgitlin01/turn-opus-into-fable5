# Retell Conversation Flow — Node Script (exact spoken lines)

Build this as a **Conversation Flow** agent in Retell. Exact spoken lines are in
quotes; bracketed notes are node configuration. Variables use Retell's
`{{variable}}` syntax and are set by data-capture nodes or function
`response_variables` (see `custom-functions/*.json`).

---

## NODE: GREETING (begin node)
Speak first:
> "Thank you for calling Freedom Water Systems!"

→ transition immediately to NODE 0.

## NODE 0 — ROUTING
> "Are you calling about sales and product information, or do you need technical support?"

- Set `{{call_type}}` = `"Sales Information"` | `"Tech Support"` (normalize: anything
  about buying, pricing, new systems, quotes → Sales Information; anything about an
  existing system, repairs, error lights, leaks, service → Tech Support).
- If ambiguous, ask once: "Just so I point you the right way — is this about getting
  a new system, or help with one you already have?"

## NODES 1–7 — DATA CAPTURE (both paths, ONE question per node)

1. "I can absolutely help with that! Can I start with your first name?" → `{{first_name}}`
2. "Thanks, {{first_name}}! And your last name?" → `{{last_name}}`
3. "What's the best email address for you?" → `{{email}}`
   — CONFIRM: "Let me make sure I have that right — that's {{email}}, correct?"
   (repeat until confirmed)
4. "And the best phone number to reach you?" → `{{phone_number}}`
   — CONFIRM: "Great — I have {{phone_number}}. Did I get that right?"
5. "What city are you in?" → `{{city}}`
6. "And which state is that?" → `{{state}}`
7. "One last quick one — is your home on city water, or a private well?" →
   `{{water_source}}` (normalize to exactly "City Water" | "Private Well")

→ branch on `{{call_type}}`.

---

## SALES PATH

### NODE S1 — announce transfer attempt
> "Perfect, thank you {{first_name}}! I'd love to get you on the phone with a senior sales agent right now. Let me check who's available — one moment."

### NODE S2 — FUNCTION: attempt_live_transfer
[speak_during_execution ON — filler examples: "Still checking for you, {{first_name}} — hang tight just a few more seconds."; "Thanks for your patience — almost there."]
[timeout 35s]

Edges:
- `transfer_status == "human_ready"` → NODE S3
- `transfer_status == "no_human"` → NODE S4
- function error / timeout → NODE S4  ← **required: same as no_human**

### NODE S3 — WARM TRANSFER (Retell native)
[Transfer Call node, type: warm transfer, destination: `{{transfer_number}}`,
human-detection/answering-machine detection ON, transfer failure edge → NODE S4]
> (to caller, while transferring) "Great news — I have a senior agent for you now. Connecting you!"

### NODE S4 — no human available
> "Thanks for holding, {{first_name}}. All of our senior agents are on other calls right now — but I can have someone call you back in about 15 minutes, or I can schedule a specific time that's convenient for you. Which would you prefer?"

Edges: caller wants quick callback → NODE S5; caller wants a specific time → NODE S6.

### NODE S5 — FUNCTION: schedule_callback
On `status == "scheduled"`:
> "Perfect — someone will call you at {{phone_number}} in about 15 minutes. We'll also text and email you a confirmation. Thanks so much!"
→ END CALL (polite goodbye).
On error/timeout:
> "You're all set, {{first_name}} — I've passed your details to the team and someone will call you back shortly. Thanks so much for calling Freedom Water Systems!"
→ END CALL.

### NODE S6 — timezone
> "Happy to! Are you Eastern, Central, Mountain, or Pacific time?" → `{{timezone}}`

### NODE S7 — FUNCTION: get_availability
On `status == "ok"`:
- If `same_day_available == true`:
  > "Are you available today at {{slot_today}} {{timezone}}?"
  - Yes → NODE S8 with `chosen_slot_iso = slot_today_iso`
  - No → "How about tomorrow at {{slot_tomorrow}} {{timezone}}?"
    - Yes → NODE S8 with `chosen_slot_iso = slot_tomorrow_iso`
    - No → offer next available: "The next opening after that is {{slot_tomorrow_day}} at {{slot_tomorrow}} — or I can just have someone call you back in about 15 minutes. What works best?" (→ S8 or S5)
- If `same_day_available == false`:
  > "The soonest opening I have is {{slot_today_day}} at {{slot_today}} {{timezone}} — would that work?"
  (then same accept/decline handling)
On `status == "no_slots"` or error/timeout → NODE S5 offer:
> "You know what, the fastest option right now is a quick callback — can I have someone call you in about 15 minutes?"

### NODE S8 — FUNCTION: book_appointment
On `booking_status == "booked"`:
> "Great, you're all set for {{booked_time}} {{timezone}}! We'll remind you by text and email one hour before and again fifteen minutes before, then call you right on time. Thanks for calling Freedom Water Systems!"
→ END CALL.
On error/timeout:
> "Hmm, that exact time just filled up on me — let me do this instead: I'll have a specialist call you back in about 15 minutes to lock in a time. Sound good?"
→ NODE S5.

---

## TECH SUPPORT PATH

### NODE T1 — announce transfer attempt
> "Thank you, {{first_name}}! Let me see if our technical support team is available — one moment."

### NODE T2 — FUNCTION: attempt_tech_transfer
[same filler + timeout config as S2]

Edges:
- `transfer_status == "human_ready"` → NODE T3
- `transfer_status == "no_human"` → NODE T4
- error / timeout → NODE T4

### NODE T3 — WARM TRANSFER (Retell native)
[Transfer Call node, warm transfer to `{{transfer_number}}` (the office line), failure edge → NODE T4]
> "I've got our support team for you — connecting you now!"

### NODE T4 — no human → notify + close
> "Our support team is tied up at the moment, but I've sent your details over to them and someone will reach out to you shortly. Thanks so much for calling!"

→ FUNCTION: send_notification_email (`call_type = "Tech Support"`,
`transfer_status = "no_human"`, include `issue_description` if the caller described
their problem) → END CALL (polite goodbye). On function error, still end politely —
post-call sync sends the summary regardless.

---

## GLOBAL / EVERY CALL

- Agent webhook (`call_analyzed`) → `{{N8N_WEBHOOK_BASE_URL}}/post_call_sync`
  (upserts GHL contact + outcome, logs the call, sends the SAS-format email).
- Define these as **post-call analysis fields** in Retell so post_call_sync can read
  them from `custom_analysis_data`: `first_name`, `last_name`, `email`,
  `phone_number`, `city`, `state`, `water_source`, `call_type`, `transfer_status`,
  `booking_status`.
- Attach the "Freedom Water Systems KB" knowledge base (see `../kb/`), retrieval:
  3–4 chunks, similarity threshold tuned high (off-topic → no match → deferral).
- KB questions may be answered at any node from the KB only, then return to the
  current node's question.
