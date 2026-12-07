---
objective: Make public site routes consistently discoverable through accurate metadata, canonical URLs, robots directives and sitemap entries.
status: pending
risk: medium
branch: dev/technical-seo
validator: Representative public pages expose valid metadata and appear in the generated sitemap, while private routes are excluded from crawling.
---

# 02 — Technical SEO

**Depends on**: —
**Blocks**: —

## Why

The root layout provides a solid metadata baseline, but the generated sitemap currently contains only the homepage and an icon. Public content routes need deliberate metadata and indexing coverage.

## Non-goals

- Do not change editorial copy, keyword strategy, or publish pages solely for SEO.
- Do not index `/admin`, `/login`, `/unauthorized`, or unpublished content.
- Do not claim ranking improvements without Search Console evidence.

## ANTS steps

### E1 — Audit indexable public routes and content sources

List public route families, their canonical URL rules and the published data required for sitemap entries.

**Signal**: An explicit route-to-indexing map distinguishes public content from private or utility routes.

### E2 — Complete route metadata

Add or correct route-level titles, descriptions, canonical URLs and Open Graph data where the public route needs content-specific metadata.

**Signal**: Representative event, meditation, celebration and sermon pages render unique, valid metadata.

### E3 — Generate an accurate crawl surface

Update sitemap and robots generation so published public routes are listed and private routes are excluded.

**Signal**: A production build produces a sitemap containing representative public URLs and a robots file that excludes private routes.

### E4 — Verify production discoverability

Inspect rendered metadata, sitemap and robots in a production-like deployment; submit or refresh the sitemap in Search Console if access is available.

**Signal**: Manual inspection confirms the intended URLs, and Search Console submission is recorded when authorized.

## Acceptance criteria

- Public route metadata is specific to the rendered content and has the correct canonical URL.
- Sitemap entries contain public, indexable pages rather than only the homepage.
- `robots.txt` excludes every private route family.
- The build and a production-like crawl-surface inspection pass.

## Validation

Planned only; no implementation validation has run.

## Files

- `app/layout.tsx` and public route metadata owners
- `next-sitemap.config.js`
- `public/robots.txt` and generated sitemap artifacts
- relevant `lib/structuredData/` generators when content metadata needs them

## Constraints

- Target branch: `dev/technical-seo` → `new`.
- Preserve the existing `metadataBase`, language alternate, PWA manifest and structured-data behavior.

**Trace**: `feat(seo): improve public route discoverability`
