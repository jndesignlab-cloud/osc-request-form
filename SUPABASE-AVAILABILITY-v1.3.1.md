# OSC MCR Form v1.3.1 — Supabase availability fix

## Why the error occurred
After enabling Supabase-first submissions, the v1.3.0 Form still sent its pre-submit availability check to the old Dashboard Apps Script JSONP URL. If that old deployment is unavailable, the Form displays **Unable to connect to the form availability service** and never reaches Supabase.

This patch changes the Form's availability check to its **osc-form Supabase Edge Function**, only when `form-v2-config.js` has `ENABLED: true`. When `ENABLED: false`, the original Apps Script form-status logic is retained.

## Update order — do not reverse

1. In Supabase → Edge Functions → **osc-form** → Code, replace the function with `supabase/functions/osc-form/index.ts` from the patch ZIP and **Deploy**. The function name and URL must remain `osc-form`, not a new slug. Verify JWT remains OFF; preserve your secrets.
2. In Supabase → Edge Functions → Secrets, ensure `OSC_FORM_SUBMISSIONS_ENABLED=enabled` if your Form should accept submissions. The same flag now controls **availability** and **actual submissions**. Optional: `OSC_FORM_CLOSED_MESSAGE` for the closed notice.
3. Only after step 1, merge the GitHub PR updating `script.js` from v1.3.0 to v1.3.1. Preserve `form-v2-config.js`, `index.html`, `style.css`, and current Apps Script code.
4. Refresh https://jndesignlab-cloud.github.io/osc-request-form/ with Ctrl+Shift+R. Check availability, then submit **one test request** using an email you control.
5. Verify exactly one row in `osc_requests`, exactly one mirrored row in the MCR Sheet, and the queued confirmation email / Google Chat notification.

## Read-only diagnostic

PowerShell:
```powershell
curl.exe -i -X POST "https://gqhgfhvljjvgvvjeeisz.supabase.co/functions/v1/osc-form" -H "Origin: https://jndesignlab-cloud.github.io" -H "Content-Type: application/json" --data "{\"action\":\"status\"}"
```

Expected JSON: `{"success":true,"enabled":true,...}` when submissions are enabled. If disabled, `enabled:false`. This endpoint never creates a request or sends email.

## Important behavior change
The Supabase secret `OSC_FORM_SUBMISSIONS_ENABLED` is the authoritative open/closed switch for **Supabase-first intake**. The old Dashboard Apps Script `getFormStatus`/toggle no longer controls it. The old availability check remains available only if you set `form-v2-config.js` to `ENABLED:false` to resume legacy submissions. Do not enable intake with different flags in different places.

## Rollback
- To stop all new Supabase requests, change `OSC_FORM_SUBMISSIONS_ENABLED=disabled` (server-side).
- If you need the old Form submission endpoint, change `form-v2-config.js` to `ENABLED:false`. Confirm the old Apps Script deployment and its availability endpoint still work before relying on rollback.
- Do not overwrite the Dashboard's `osc-api`, Google Sheet, or Apps Script mail bridge.
