# AGENTS.md

## Project

Ensemble pour le Royaume is a Next.js 15 website for a French Christian community. It includes public events, meditations, celebrations, sermons and news, plus a protected admin area.

## Commands

```bash
npm run dev
npm run build
npm run lint
npm run type-check
npm run check
```

Use Vitest for new tests; no test runner is configured yet.

## Architecture and constraints

- Keep the data path `Supabase → lib/*.ts → component → UI`.
- `lib/` owns typed CRUD and business logic. Components render; do not add direct Supabase calls to components or hooks.
- `middleware.ts` owns `/admin/*` authorization. Use `lib/supabaseClient.ts` for the application clients and `createMiddlewareClient()` only in middleware.
- Use shadcn/ui for new UI primitives. Put generic formatting in `lib/utils/` and JSON-LD generators in `lib/structuredData/`.
- Required public environment variables: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_IMAGES_URL`, and `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`.
- Keep changes small and typed; do not add an abstraction without a current source of complexity.

## Documentation

Keep this file and `CLAUDE.md` aligned when commands, architecture or integrations change. `CLAUDE.md` contains the project-specific technical-debt list.

<!-- workflow-kit:start -->
Workflow authority: [.workflow/PROJECT_RULES.md](.workflow/PROJECT_RULES.md).
Read `.workflow-kit.env` and the installed module rules; load only relevant context.
<!-- workflow-kit:end -->
