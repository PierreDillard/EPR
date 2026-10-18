# lib/

All business logic and data access. Components call functions from here — nothing else.

## Supabase clients

Two clients, used in different contexts:

| Client | Where to use |
|--------|-------------|
| `supabaseClient.ts` → `supabase` | Server components, API routes, one-off server usage |
| `supabaseClient.ts` → `clientSupabase` | Client-side code and lib functions called from client side |
| `createMiddlewareClient()` | `middleware.ts` only |

Do not instantiate a Supabase client directly in components.

## Data modules (one per domain)

Each file exports typed CRUD functions for one Supabase table:

| File | Table |
|------|-------|
| `event.ts` | `evenements` |
| `events-infos.ts` | `evenement_infos` (joined details) |
| `meditations.ts` | `meditations` |
| `celebrations.ts` | `celebrations` |
| `videos.ts` | `predications` (YouTube embeds) |
| `dashboard.ts` | Aggregated stats queries |

## Services

`services/UploadService.ts` — image upload/delete against the external image server (`NEXT_PUBLIC_IMAGES_URL`). Returns the full public URL. Use this whenever an admin form needs image upload; do not call the image server directly from components.

## Utils

`utils/utils.ts` — `cn()` (Tailwind class merge) + `getYoutubeId()`.
`utils/formater.tsx` — `formatDate`, `formatDateTime`, `formatRelativeDate`, `formatMeditationDate` (all French locale via `date-fns`).
`utils/retry.ts` — exponential-backoff retry wrapper for rate-limited calls (HTTP 429).

## Structured data

`structuredData/` — JSON-LD generators for SEO. Call from Server Components, not client components.

## Rules

- All Supabase queries live here, never in components or hooks.
- Each function must be typed: explicit return type using interfaces from `types/`.
- When adding a new content type, create a new `lib/<domain>.ts` file — do not extend an existing one.
