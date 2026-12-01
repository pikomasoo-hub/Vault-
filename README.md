# YungAdz Vault - Phase 1 (Foundation)

Includes: Next.js + Tailwind skeleton, security headers, Supabase schema + RLS, atomic payment approval,
audit log, owner bootstrap, CMS-backed settings, admin-controlled theme, light/dark/system toggle.

## Setup
1. `npm install`
2. Create a Supabase project. In the SQL editor, run in order:
   `supabase/migrations/0001_schema.sql`, `0002_rls_and_functions.sql`, `0003_seed.sql`
3. `cp .env.example .env.local` and fill in the keys (Project Settings > API).
   `SUPABASE_SERVICE_ROLE_KEY` and `VISITOR_COOKIE_SECRET` stay server-side only.
4. `npm run dev`

## Create the owner (no default admin exists)
1. Register your own account normally (Phase 4 adds /register; until then use Supabase Dashboard > Authentication > Add user).
2. Run once in the SQL editor: `select public.bootstrap_owner('you@example.com');`
   It fails if any admin already exists.

## Deploy
Import the repo into Vercel and add the same env vars. Never expose the service-role key with a NEXT_PUBLIC_ prefix.

## Security notes
- Bank details are stored with is_public=false; they will be served only by a server route on the checkout page.
- Theme CSS is built from a zod whitelist; no arbitrary CSS/JS from the editor.
- audit_logs is append-only (trigger blocks update/delete).
- Verify RLS yourself before launch (Supabase Dashboard > Advisors).
