---
objective: Record reliable GA4 page views without loading analytics when no measurement ID is configured.
status: pending
risk: medium
branch: dev/google-analytics
validator: A production-like browser session sends a GA4 page view on initial load and client-side navigation only when the configured measurement ID is present.
---

# 01 — Google Analytics 4

**Depends on**: —
**Blocks**: —

## Why

The site needs usable GA4 page-view analytics. Existing `GoogleAnalytics` and `AnalyticsWrapper` components are present, but the script component is not mounted by the root layout.

## Non-goals

- Do not add product-event tracking, Google Tag Manager, or a cookie-consent solution without a separate product and legal decision.
- Do not commit a GA measurement ID or load analytics when the public environment variable is absent.

## ANTS steps

### E1 — Define the GA4 configuration contract

Document `NEXT_PUBLIC_GA_ID`, its deployment configuration, and the expected no-ID behavior.

**Signal**: The project documentation names the variable and the application renders without analytics when it is unset.

### E2 — Mount the existing GA script once at the root

Connect `GoogleAnalytics` to the root provider or layout only when `NEXT_PUBLIC_GA_ID` is defined.

**Signal**: One `googletagmanager.com/gtag/js` request is present on an initial page load with a configured ID.

### E3 — Keep SPA navigation tracking accurate

Align `AnalyticsWrapper` with the mounted script and make the page path include the query separator when search parameters exist.

**Signal**: A client-side navigation sends exactly one GA4 page-view configuration event for its URL.

### E4 — Verify the external integration

Validate the configured production-like deployment with browser network inspection and GA4 DebugView or Realtime.

**Signal**: The initial load and one client-side navigation are visible in the chosen GA4 verification view.

## Acceptance criteria

- Analytics is absent when `NEXT_PUBLIC_GA_ID` is unset.
- With a configured ID, the GA script loads once and route changes emit the expected page-view events.
- No measurement ID is committed to the repository.
- The privacy/consent choice is documented before enabling production collection.

## Validation

Planned only; no implementation validation has run.

## Files

- `app/layout.tsx` or `components/providers.tsx`
- `components/GoogleAnalytics.tsx`
- `components/analytics-wrapper.tsx`
- environment-variable documentation

## Constraints

- Target branch: `dev/google-analytics` → `new`.
- Preserve the existing Vercel Speed Insights integration.

**Trace**: `feat(analytics): enable conditional GA4 page tracking`
