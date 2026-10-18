# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Ensemble pour le Royaume** — Next.js 15 website for a French Christian community platform. Sections: events, meditations, celebrations, predications (sermons), news. Includes a protected admin area.

## Commands

```bash
npm run dev          # Start dev server
npm run build        # Production build (runs next-sitemap postbuild)
npm run lint         # ESLint
npm run type-check   # TypeScript check (no emit)
npm run check        # lint + type-check combined
```

No test runner is configured yet — use Vitest for new tests.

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
NEXT_PUBLIC_SUPABASE_ANON_KEY
NEXT_PUBLIC_IMAGES_URL        # external image server
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY
```

## Implementation Rules

- Keep the data path `Supabase → lib/*.ts → component → UI`; do not add direct Supabase calls to components or hooks.
- Keep business and formatting logic out of UI components; use `lib/` and `lib/utils/`.
- Use shadcn/ui for new primitives, verify types before adding components, and add Vitest tests for new behavior.
- Prefer small, explicit changes. Do not introduce abstractions without an existing source of complexity.

---

## Known Tech Debt (audit 2026-03-28)

These are documented violations to fix progressively — do NOT replicate them:

| File | Issue | Priority |
|------|-------|----------|
| `lib/event.ts` | Mixes CRUD + image cleanup + rollback logic | HIGH |
| `app/api/admin/predications/route.ts` | YouTube API + DB insert + validation in one route handler | HIGH |
| `utils/event.ts` | `validEventTypes` array unused, `getValidEventType()` reimplements same logic | MEDIUM |
| `types/predications.ts` | `VideoProps` missing `duration`; `video_id` vs `youtube_id` inconsistency | MEDIUM |
| `lib/services/UploadService.ts` | Reconstructs filename from URL (fragile if query params present) | MEDIUM |
| `app/page.tsx` | `console.log` of Supabase credentials present | LOW |
| `utils/event.ts` | Hardcoded IP fallback for `NEXT_PUBLIC_IMAGES_URL` | LOW |

<!-- workflow-kit:start -->
Workflow authority: [.workflow/PROJECT_RULES.md](.workflow/PROJECT_RULES.md).
Read `.workflow-kit.env` and the installed module rules; load only relevant context.
<!-- workflow-kit:end -->
