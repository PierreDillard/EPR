# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Ensemble pour le Royaume** — Next.js website (currently 15.5.29, pinned in `package.json` and `package-lock.json`) for a French Christian community platform. Sections: events, meditations, celebrations, predications (sermons), news. Includes a protected admin area.

## Branches and deployment

- Base new work on GitHub's `main`, the Vercel production branch. Use a dedicated `dev/*` branch to test changes in Preview.
- Vercel serves [the public site](https://www.ensemblepourleroyaume.com/) from project `epr`. The apex domain redirects to `www`. A push to `main` can publish automatically.
- Verify the deployment attached to the public domain by commit SHA. A successful build alone does not establish which commit the domain serves.
- The December 2026 rollout put Next.js 15.5.29 on `main` at [`a93e86c`](https://github.com/PierreDillard/EPR/commit/a93e86c4b72ee97bdfaed0677daa28fef680c7b6). Dependabot marked alerts [#47](https://github.com/PierreDillard/EPR/security/dependabot/47) and [#89](https://github.com/PierreDillard/EPR/security/dependabot/89) fixed.

## Commands

```bash
npm run dev          # Start dev server
npm run build        # Production build (runs next-sitemap postbuild)
npm run lint         # ESLint
npm run type-check   # TypeScript check (no emit)
npm run check        # lint + type-check combined
```

No test runner is configured yet. Use Vitest for new tests.

## Architecture

### Data Flow
```
Supabase DB → lib/*.ts (data fetching) → Server/Client Components → UI
```

- **`lib/*.ts`** — one file per content domain (meditations, events, celebrations, predications, videos…). Each exports typed CRUD functions using the Supabase client. Business logic lives here, never in components.
- **`lib/services/UploadService.ts`** — image upload/delete against an external image server (`NEXT_PUBLIC_IMAGES_URL`).
- **`lib/utils/`** — pure formatting helpers.
- **`lib/structuredData/`** — JSON-LD structured data generators.

### Auth & Routing
- `middleware.ts` guards `/admin/*` routes: checks Supabase session + `admins` table membership. Redirects unauthenticated to `/login`, unauthorized to `/unauthorized`. Also strips tracking query params (`fbclid`, `utm_*`).
- Test admin changes with a real admin session and also verify that a visitor without a session is redirected to `/login`. After a signing-key rotation, use a fresh session to rule out stale cookies.
- Supabase clients: `lib/supabaseClient.ts` exports `supabase` and `clientSupabase`; `middleware.ts` owns `createMiddlewareClient()`. The direct client creation in the meditation admin pages is legacy; new data access belongs in `lib/`.

### App Structure
```
app/
  page.tsx           — public homepage, assembles section components
  layout.tsx         — root layout: ThemeProvider, NavigationWrapper, Footer, Toaster, SW
  admin/             — protected admin area (dashboard, events, meditations, celebrations, predications)
  api/               — API routes
  login/             — auth page
components/
  sections/          — full-page sections (hero, vision, celebrations, predications…)
  layout/            — navigation wrapper
  admin/             — admin UI (forms, lists, editor)
  ui/                — shadcn/ui primitives only
types/               — shared TypeScript interfaces per domain
```

### Key Environment Variables
```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY    # Supabase publishable key
NEXT_PUBLIC_IMAGES_URL        # external image server
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY
```

All `NEXT_PUBLIC_*` values can reach the browser. Set `NEXT_PUBLIC_SUPABASE_ANON_KEY` to the project's `sb_publishable_...` key in local development and in every Vercel environment used by EPR. Keep privileged keys, signing secrets and management tokens out of these variables, logs and client bundles.

EPR's legacy `anon` and `service_role` keys are disabled. The former HS256 signing key was revoked and Supabase Auth now signs sessions with ES256. To roll back application code, rebuild with the current publishable key. Older deployment artifacts may still contain the revoked credential.

## Implementation Rules

- Keep the data path `Supabase → lib/*.ts → component → UI`; do not add direct Supabase calls to components or hooks.
- Keep business and formatting logic out of UI components; use `lib/` and `lib/utils/`.
- Use shadcn/ui for new primitives, verify types before adding components, and add Vitest tests for new behavior.
- Prefer small, explicit changes. Do not introduce abstractions without an existing source of complexity.

---

## Known Tech Debt (audit 2026-03-28)

| File | Issue | Priority |
|------|-------|----------|
| `lib/event.ts` | Mixes CRUD + image cleanup + rollback logic | HIGH |
| `app/api/admin/predications/route.ts` | YouTube API + DB insert + validation in one route handler | HIGH |
| `utils/event.ts` | `getValidEventType()` duplicates the event type validation used by `isValidEventType()` | MEDIUM |
| `types/predications.ts` | `VideoProps` missing `duration`; `video_id` vs `youtube_id` inconsistency | MEDIUM |
| `lib/services/UploadService.ts` | Reconstructs filename from URL (fragile if query params present) | MEDIUM |
| `app/page.tsx` | Remove the home page debug log that prints the configured Supabase key | HIGH |
| `utils/event.ts` | Hardcoded IP fallback for `NEXT_PUBLIC_IMAGES_URL` | LOW |
