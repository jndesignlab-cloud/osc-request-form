# OSC MCR Form v1.3.0 — Supabase-first (staged)

This branch preserves the existing form's fields, style, privacy modal, availability checks, and RID success modal.

**Safe default:** `form-v2-config.js` has `ENABLED: false`. Until the new Supabase backend has been deployed and tested, submissions still use the existing Form Apps Script endpoint.

When enabled, requests go **first to Supabase**, with a single unique RID and a unique retry token. The existing OSC Workspace `osc_sheet_outbox` bridge mirrors records to Google Sheets. The existing Dashboard Apps Script sends a *Request Submitted* email and a Google Chat alert via queued jobs. Later, staff use Dashboard **Mark Received** to assign staff, record the actual receipt timestamp, and send the separate *Request Received* email.

## Backend dependencies (deploy before enabling)

- SQL migration `202612100005_osc_form_supabase_first.sql` after OSC Workspace migrations 001–004.
- Separate Supabase Edge Function **`osc-form`**, JWT verification OFF. The working Dashboard `osc-api` is unchanged.
- Supabase secrets: `OSC_BRIDGE_SECRET` (existing), `OSC_FORM_RATE_SALT` (new random 32+ characters), `OSC_FORM_ALLOWED_ORIGINS=https://jndesignlab-cloud.github.io`, and `OSC_FORM_SUBMISSIONS_ENABLED` (keep disabled until cutover).
- Update the **Dashboard** `OSC-Supabase-Bridge.gs` to support the `submitted_notice` MailApp template.
- Add `OSC-V2-Form-Chat.gs` to the same **Dashboard** Apps Script project; set `OSC_V2_FORM_FUNCTION_URL` and run `oscV2InstallFormChatSchedule`. The current Chat webhook remains private in Apps Script.
- Verify the Dashboard's existing one-minute MailApp + Google Sheets bridge schedule is active.

The backend SQL, Edge Function, and Apps Script companion files are supplied in the migration package accompanying this PR. They are **not** installed by merging this frontend branch.

## Cutover and rollback

1. Test backend with a test email, check **exactly one** Supabase row, Google Sheet row, Submitted email, and New Request Chat card.
2. Enable `OSC_FORM_SUBMISSIONS_ENABLED=enabled` in Supabase and `ENABLED:true` in this frontend config.
3. Confirm staff **Mark Received** produces a second acknowledgement with assigned staff CC.
4. To stop public intake: turn off `OSC_FORM_SUBMISSIONS_ENABLED` first. To restore old endpoint: set frontend `ENABLED:false`.

Never put a service-role key, bridge secret, or Chat webhook in this public repository. No real requests should be used for smoke testing until staging succeeds.

**Known risk:** Anonymous direct entry on the Dashboard exposes requester information to anyone who reaches its public endpoint; secure it before treating this as a production system.
