# BeeBite Restaurant Suite — Vercel project

## Pages
- `/` — customer ordering website and staff entry point
- `/super-admin` — standalone System Super Admin portal (separate page, not a side-menu item)

## Deploy to Vercel
1. Upload this entire project folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Framework preset: **Other**. Build command: leave empty. Output directory: `.` (or leave the default for a static project).
4. Deploy. Vercel uses `vercel.json` to route `/super-admin` to `super-admin.html`.

## Demo access
- Staff: `admin@beebite.local` / `admin123`
- System Super Admin: `owner@beebite.local` / `BeeBiteOwner2026`

## Important limitations
This is a static browser prototype. It uses `localStorage`, so data is only shared between pages in the same browser profile on the same device. It is **not** secure multi-user authentication and does not synchronize separate customers, employees, branches, or devices. The demo credentials and browser-side permissions are visible to anyone who inspects the source. Do not use it for real customer data, payroll, payment details, or production access control.

### Recommended production upgrade
Use **Next.js + Supabase**: Supabase Auth for customer and employee login, server-side role checks for Super Admin, PostgreSQL shared database, Row Level Security (RLS), Realtime for queues and support chat, and audit logging. Keep `/super-admin` protected by a server-verified `super_admin` role. Add a payment provider such as Maya/GCash through a compliant payment gateway; never store card or wallet credentials in this website.
