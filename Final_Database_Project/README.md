# Wasla (وصلة) — Supabase Database Foundation

This repository contains the database and Supabase setup collected from the two Claude conversations available as of 2026-12-10. It is a database/backend foundation, **not a complete runnable application**. No frontend or application API code was present in the supplied conversations.

## Repository structure

```text
wasla-github-ready/
├── README.md
├── supabase/
│   ├── migrations/
│   │   ├── 01_schema_as_run.sql
│   │   ├── 02_alter_profiles.sql
│   │   └── 03_auth_trigger.sql
│   │   └── 04_storage_buckets_and_policies.sql
│   ├── schema.sql
│   └── reference/account1/
│       ├── storage_policies_executed.sql
│       ├── storage_policies_v1_original.sql
│       └── handle_new_user_INCOMPLETE.sql
├── docs/
│   ├── schema_map_v1.mmd
│   ├── schema_map_v2.mmd
│   ├── wasla_schema_map.pdf
│   └── account1_supabase_summary.pdf
└── tools/
    └── make_schema_pdf.py
```

## SQL execution order

For a **new, empty Supabase project**, the collected execution order documented by the source material is:

1. `supabase/migrations/01_schema_as_run.sql`
2. `supabase/migrations/02_alter_profiles.sql`
3. `supabase/migrations/03_auth_trigger.sql`
4. `supabase/migrations/04_storage_buckets_and_policies.sql`
5. `supabase/migrations/05_comments_likes_rls.sql` (comments, likes, indexes, RLS for profiles/posts/comments/likes)

`supabase/schema.sql` is an alternative consolidated schema for documentation or a new empty database. Do **not** run it after steps 1 and 2, because it creates the same tables and includes the added profile columns already.

Do not run the archived account-1 Storage policy files in addition to migration 04. They define overlapping policies and are kept only to preserve the original material. The archived `handle_new_user_INCOMPLETE.sql` is explicitly incomplete and must not be run; use migration 03 instead.

These files were collected from conversation exports. Before applying them to an existing/production Supabase project, inspect the current database state and back it up. SQL migrations may fail if objects already exist or have been changed.

## What is included

- Five tables: `profiles`, `ecosystem_directory`, `posts`, `conversations`, `messages`.
- Additional profile fields: `governorate`, `city`, `university`, `faculty`, `phone`.
- `handle_new_user()` function and `on_auth_user_created` trigger.
- Three Storage buckets: `avatars`, `post-images`, `portfolio-assets`.
- Four Storage policies for public read and authenticated owner upload/update/delete.
- Schema map source files and generated PDF documentation.

## Known gaps in the collected work

According to the supplied README and SQL files, the following were not present in either conversation export at this stage:

- Frontend application code.
- Application backend/API or Edge Functions.
- Row Level Security enablement and RLS policies for the five public tables.
- Database indexes and additional constraints.
- A written security plan.

The Storage policies do not replace table-level RLS policies. Review and design table RLS before using real user data or deploying the application publicly.

## Supabase Auth configuration notes

The source README records that Google OAuth credentials were configured in the Supabase dashboard and were not included in the conversation. Keep Client Secrets and service-role keys out of Git. Configure provider credentials and redirect URLs through the Supabase dashboard or secure environment configuration.

## Secrets

Never commit `.env`, passwords, Google Client Secrets, Supabase `service_role` keys, or other private credentials. If environment variables are needed later, add a sanitized `.env.example` containing variable names only, with placeholder values.

## Collaboration

Team members can clone this repository and review the SQL/docs. Coordinate migration application so the same migration is not independently re-run against the shared Supabase project. Use branches and pull requests for changes.

## API routes (Week 2 / W2-T3-A and W2-T3-B)

Next.js App Router route handlers (`app/api/...`), using `@supabase/ssr`. Run migration 05 first, copy `.env.example` to `.env.local`, then `npm install && npm run dev`. All routes require a signed-in user (401 otherwise); RLS is enforced because every query runs as the user.

| Route | What it does |
|---|---|
| `GET /api/posts?category=&governorate=&tag=&page=&limit=` | Feed, newest first, with author, `likes_count`, `comments_count`, `liked_by_me` |
| `POST /api/posts` | `{title, content, category, tags?, image_url?}`; author comes from the session |
| `GET/POST /api/posts/:id/comments` | List / add a comment |
| `POST/DELETE /api/posts/:id/like` | Like / unlike (idempotent) |
| `POST /api/upload` | multipart `file` + `bucket`; max 2 MB (avatars) / 5 MB; JPEG/PNG/WebP detected by magic bytes; stored under `<uid>/` |
| `GET /api/profile[?id=]` | My profile (with phone) or another user's (no phone) |
| `PATCH /api/profile` | Partial update of an allow-listed set of fields, incl. startup/portfolio fields and `is_open_to_work` |

Unit tests for the validation helpers: `npm test` (Node 22+).

Still open: RLS for `conversations`, `messages`, `ecosystem_directory`; `phone` is readable by any signed-in user straight from Supabase (the API hides it, RLS does not).

## How to run the whole project (final merged version)

**1. Database (Supabase SQL Editor), once, in this order:** `01` -> `02` -> `03` -> `04` -> `05` from `supabase/migrations/`. Do not run `schema.sql` or anything in `supabase/reference/`.

**2. Environment:** copy `.env.example` to `.env.local` and fill in your Project URL (just `https://<ref>.supabase.co`, no `/rest/v1/`) and your *publishable* key. Never use the `secret` / `service_role` key here.

**3. App:**

```text
npm install
npm test        # unit tests for lib/validation.ts (Node 22+)
npm run dev     # http://localhost:3000
```

Without a signed-in user every `/api/...` route answers `401 {"error":"Unauthorized"}` - that is the expected behaviour.

## What was merged into this final version

- Original team work: the whole Supabase foundation (migrations 01-04, `schema.sql`, reference files, docs, tools).
- Added later: migration 05 (comments, likes, indexes, RLS), the API routes (W2-T3-A / W2-T3-B), `lib/*`, tests, `docs/schema_map_v3.mmd`.
- Added to make the folder runnable on its own: `next.config.ts`, minimal `app/layout.tsx` and `app/page.tsx` (placeholders), `.gitignore`.
- `package.json` pins `next ^16.5.1` (the version the local `create-next-app` project used). No `package-lock.json` is included; `npm install` creates one.

## Not included / still open

- The local `wasla` folder generated by `create-next-app` and its `.env.local` were on the developer's computer only, so they could not be merged; their role is covered by the files listed above.
- No Frontend, no sign-in page. The API was only checked by `next build` and an unauthenticated request (401), not with a signed-in user.
- RLS is still missing for `conversations`, `messages`, `ecosystem_directory`; `profiles.phone` is readable by any signed-in user directly through Supabase.
- `docs/wasla_schema_map.pdf` and `schema_map_v2.mmd` predate comments/likes; `schema_map_v3.mmd` is current.
