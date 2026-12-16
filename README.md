# HEMAYAT

A Persian support-campaign website hosted on GitHub Pages, with Supabase providing the shared campaign data and administrator authentication.

## Deploy
The workflow in `.github/workflows/pages.yml` deploys the repository root to GitHub Pages whenever a commit is pushed to `main`.

## Shared campaign progress
- Goal and collected amount are stored in the Supabase table `public.campaign_progress`.
- Visitors can read the progress publicly.
- Only the authenticated administrator email configured in the database policy can update the values.
- Updates are broadcast to visitors in real time through Supabase Realtime.

## Administrator access
- The admin entry is at the bottom of the website.
- The configured admin email is `ebidarya630@gmail.com`.
- The admin must first pass the private admin-file check, then sign in with the Supabase Auth password.
- Create the administrator account in Supabase Dashboard → Authentication → Users. Do not enable public sign-ups for this project.
- Never put a Supabase service-role key in the website. The frontend uses only the publishable key; row-level security protects updates.

## Static-only limitations
- The website is hosted statically on GitHub Pages; Supabase is used only for shared campaign data and authentication.
- Receipt sharing uses the device's native share sheet. Files are not automatically uploaded or stored by the website.
- The card-to-card payment method is manual; there is no online payment gateway.

## Campaign defaults
- Goal: 200,000,000 toman
- Collected: 0 toman
- Card number is displayed as supplied by the campaign owner.
