# app/

Next.js 15 App Router. All routes live here.

## Route structure

| Path | Role |
|------|------|
| `/` | Public homepage — assembles section components, fetches latest meditations server-side |
| `/login` | Auth page (Supabase) |
| `/unauthorized` | Shown when authenticated user is not in `admins` table |
| `/admin/*` | Protected admin area — guarded by `middleware.ts` |
| `/api/*` | API routes |

## Admin sub-routes

- `/admin/dashboard` — stats overview
- `/admin/events` — event CRUD
- `/admin/meditations` — meditation CRUD (new/[id]/edit)
- `/admin/celebrations` — celebration CRUD
- `/admin/predications` — predication (sermon) CRUD

## Conventions

- Pages are `async` Server Components by default. Fetch data directly in the page using `lib/*.ts` functions.
- Client interactivity is isolated in child components marked `'use client'`.
- `layout.tsx` at each level handles shared UI (admin nav at `/admin/layout.tsx`, root nav/footer at root `layout.tsx`).
- `sw-register.tsx` handles PWA service worker registration client-side.
- `globals.css` is the single CSS entry point — do not add component-level CSS files.
