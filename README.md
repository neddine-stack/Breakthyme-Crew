# BreakThyme Crew Portal

Mobile-first crew portal for BreakThyme Crew Flow. This repository is the **Crew Portal only**; keep the Admin Portal separate. Both portals use the same Supabase project and database.

## Crew features
- Email sign-up and sign-in
- Browse published jobs and submit applications
- View application status and approved shift schedule
- View attendance records entered by the event admin
- View completed job history
- View hourly MYR payment records and paid/pending totals

## Supabase connection
The frontend uses the existing Supabase project URL and its browser-safe publishable key. A publishable key is intended for browser use. Never place a Supabase service-role or secret key in this repository.

The existing database schema is in `supabase/schema.sql`. If the shared database has already been initialized by the existing BreakThyme app, do not run it again unless you intend to update the shared schema. Crew permissions are enforced by Supabase Row Level Security.

## Attendance
This portal currently displays attendance entered by the admin portal. QR check-in is not enabled yet because the existing shared schema does not define a secure QR-token validation flow. Do not treat a scanned job ID as proof of attendance.

## Deploy
Enable GitHub Pages for the `main` branch (root folder). The portal will then be available at the repository's GitHub Pages URL.
