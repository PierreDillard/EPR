# utils/

Pure functions scoped to the **event domain**. No Supabase calls, no React, no side effects.

## Files

| File | Exports |
|------|---------|
| `event.ts` | `getDefaultEventImage(type)`, `getImageUrl(image)`, `formatDateForInput`, `formatTimeForInput`, `getBadgeColor(type)`, `isValidEventType(type)`, `getValidEventType(type)` |
| `eventsDate.ts` | `getNextSunday()`, `setEventTime(baseDate, adresse)` — computes next recurring meeting dates for fixed venues |
| `youtube.ts` | `getYoutubeVideoId(url)` — extracts video ID from any YouTube URL format |

## Note on `lib/utils/`

There is a second utils layer at `lib/utils/` for **app-wide** helpers:
- `lib/utils/utils.ts` → `cn()`, `getYoutubeId()` (prefer `utils/youtube.ts` for new code)
- `lib/utils/formater.tsx` → French date formatting with `date-fns`
- `lib/utils/retry.ts` → exponential backoff for HTTP 429

**Rule:** domain-specific event helpers stay in `utils/`. Generic/cross-domain helpers go in `lib/utils/`. Do not mix them.
