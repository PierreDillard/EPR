# types/

Shared TypeScript interfaces. One file per domain — mirrors `lib/` structure.

## Files

| File | Key types |
|------|-----------|
| `event.ts` | `Event`, `Evenement`, `EvenementInfo`, `EvenementComplet`, `EventStats`, `EventType` |
| `meditations.ts` | `Meditation` |
| `celebrations.ts` | Celebration-related interfaces |
| `predications.ts` | Predication (sermon) interfaces |
| `vision.ts` | Vision section data |
| `sections.ts` | `SectionTitleProps` and other shared UI prop types |
| `supabase.ts` | Auto-generated Supabase `Database` type with full `Row`/`Insert`/`Update` shapes |

## Rules

- `supabase.ts` reflects the actual DB schema — update it when tables change.
- `Event` and `Evenement` are near-duplicates (historical). Prefer `Evenement` for new code; `Event` exists for legacy compatibility.
- `EventType` union (`'reunion' | 'formation' | 'celebration' | 'evangelisation' | 'seminaire' | 'meditation'`) is the single source of truth for event categories — validate against it using `isValidEventType()` from `utils/event.ts`.
- Do not define types inline in components or lib files — always import from here.
