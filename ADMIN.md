# CyberPatriot vault admin dashboard

`admin.html` (live copy: `xorbit-main/cyberpatriot/admin.html` → xorbit.org/cyberpatriot/admin.html)
lets admins upload images and any other file type into the vault, plus list, rename/move and
delete files and folders. Keep this repo's `index.html` and `admin.html` in sync with the xorbit-main copies.

## How it fits together

- **Bytes** live in the private Supabase Storage bucket `cyberpatriot` (no storage policies,
  so the anon key can't read or write it). Object keys are random (`f/<uuid>`), so renames
  and moves only change the database row.
- **Index**: `cyberpatriot_files` still has one row per vault path. New rows have
  `object_key`; old rows keep `content_b64` and keep working until an admin clicks
  "Move to Storage" on the dashboard.
- **Admins**: `cyberpatriot_admins` (bcrypt passwords, one-time setup codes stored hashed,
  lockout after 8 failed attempts for 15 minutes) and `cyberpatriot_admin_sessions`
  (random tokens, stored hashed, 12 hours).
- **Server-side checks**: every admin action goes through a security-definer SQL function
  that checks the session token. Actions that touch Storage go through the edge function
  `xorbit-main/supabase/functions/cyberpatriot`, which calls those SQL functions (with the
  service role) before signing upload/download URLs or deleting objects.
- The vault login (`cyberpatriot_users`) can only read. `cyberpatriot_put` is switched off,
  so `upload.py` no longer works; use the dashboard.

## Setup (once)

1. Run `admin-setup.sql` in the Supabase SQL editor (gitignored; no secrets in it).
2. Deploy the edge function from `xorbit-main`: `supabase functions deploy cyberpatriot`
3. Create the admin accounts and get their one-time setup codes in the SQL editor:
   `select public.cyberpatriot_admin_invite('dburns') as dburns, public.cyberpatriot_admin_invite('dreimer') as dreimer;`
   Give each person their code privately. Codes expire after 7 days.
4. Each admin opens `/cyberpatriot/admin.html` → **First-time setup**, enters username +
   code, and picks their own password.

Forgot a password: `select public.cyberpatriot_admin_invite('dreimer', p_reset => true);`
(clears the password, signs them out, returns a new code).

## Limits

Supabase's free plan caps a single upload at 50 MB (Storage → Settings, "Upload file size
limit", can be raised on Pro). Uploads run 3 at a time with per-file and total progress.
