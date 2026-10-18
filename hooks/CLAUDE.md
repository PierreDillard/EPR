# hooks/

Custom React hooks. Kept minimal — only when a stateful browser API needs encapsulation.

## Hooks

| Hook | Role |
|------|------|
| `useMediaQuery(query)` | Returns whether a CSS media query matches; subscribes to changes |
| `useGARouteChange()` | Fires `gtag` page_path event on route change (used in `AnalyticsWrapper`) |
| `use-toast.ts` | shadcn/ui toast state (generated — do not edit manually) |

## Rules

- Hooks must not contain business logic or direct Supabase calls — delegate to `lib/`.
- Data-fetching hooks belong in `components/` co-located with the component that uses them (via SWR), not here.
- Add a hook here only when the same browser-API abstraction is needed in 2+ unrelated components.
