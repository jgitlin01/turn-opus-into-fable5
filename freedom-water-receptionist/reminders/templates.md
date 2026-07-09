# Reminder Templates (source of truth)

These four templates are implemented verbatim (with merge fields interpolated) in
the "Compute Reminder Schedule" Code node of
`../n8n/workflows/03-reminder-engine.json` — keep the two in sync. All sends are
gated by `NOTIFICATION_MODE` (TEST → only `TEST_EMAIL` / `TEST_SMS_NUMBER`).

The engine also sends an immediate **confirmation** email + SMS when triggered with
`send_confirmation: true` (used by both `schedule_callback` and `book_appointment`,
since a 15-minute callback happens before either reminder window opens).

--- ONE-HOUR EMAIL ---
Subject: Reminder: Your Freedom Water Systems call is in 1 hour

Hi {{first_name}},

This is a friendly reminder that your call with a Freedom Water Systems specialist is
coming up in about one hour, at {{appointment_time}} {{timezone}}.

We'll call you at {{phone_number}}. If you need to reschedule, just reply to this email
or call us at {{company_phone}}.

Talk soon,
The Freedom Water Systems Team

--- ONE-HOUR SMS ---
Hi {{first_name}}, this is Freedom Water Systems. Your call with our specialist is in
about 1 hour, at {{appointment_time}} {{timezone}}. We'll call you at {{phone_number}}.
Need to reschedule? Reply here or call {{company_phone}}.

--- FIFTEEN-MINUTE EMAIL ---
Subject: Your Freedom Water Systems call is in 15 minutes

Hi {{first_name}},

Your call with a Freedom Water Systems specialist is coming up in about 15 minutes, at
{{appointment_time}} {{timezone}}. We'll be calling you at {{phone_number}} shortly —
please keep an eye on your phone.

Looking forward to speaking with you,
The Freedom Water Systems Team

--- FIFTEEN-MINUTE SMS ---
Hi {{first_name}}, your Freedom Water Systems call is in ~15 minutes ({{appointment_time}}
{{timezone}}). We'll call {{phone_number}} shortly. See you then!

## Scheduling notes

- Reminders fire at T-60min and T-15min relative to `appointment_time`; any reminder
  whose fire time is already in the past (e.g. the 15-minute callback) is skipped
  automatically.
- The shipped implementation uses n8n **Wait-until** nodes, which require the
  Reminder Engine workflow to be ACTIVE (waits >65s are persisted to the n8n
  database and survive restarts).
- **Preferred production alternative** (per the build brief): let GoHighLevel's
  native appointment reminders fire off the synced Cal.com appointment instead —
  build a GHL workflow "Appointment reminder" with the same four templates, and
  disable the T-60/T-15 branch here to avoid double-sends. The n8n engine remains
  the source of the immediate confirmation either way.
