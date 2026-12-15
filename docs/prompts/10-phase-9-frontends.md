# Phase 9 — Frontends: customer site (Next.js) and admin (Vite + React + TS)

Read `CLAUDE.md`, `docs/feature-parity.md` (screen rows), the legacy FE `src/` (pages, features, apis, utils/authStorage.js, utils/authorizedAxios.js, locales) and the OpenAPI spec first. You may split this phase into 9a (admin) and 9b (web) PRs.

## Goal
Feature parity with a cleaner UX, typed end-to-end, with no auth state in localStorage.

## Shared rules
- API access **only** through `packages/api-client` (generated) + TanStack Query v5. No hand-written fetch URLs, no axios interceptors storing tokens.
- API calls go same-origin through `/api/*` (Next.js rewrites / Vite dev proxy / hosting rewrites), per CLAUDE.md §8.
- Auth: cookies only. The frontend learns "who am I" from `GET /me`. Silent refresh on 401 with a single in-flight refresh (mutex). Send the CSRF token header on mutations. Route guards are UX only; the API enforces access.
- Forms: react-hook-form + zod resolver using the **same schemas** from `packages/contracts`.
- UI: Tailwind + shadcn/ui from `packages/ui`, design tokens, light/dark, accessible (WCAG 2.2 AA: keyboard, focus, labels, contrast). Use only that one UI stack.
- i18n vi/en/zh migrated from legacy `src/locales/*`, with no hardcoded strings. Dates/currency formatted with `Intl` in the clinic timezone.
- Error handling: Problem Details → friendly localised messages. Global error boundary + Sentry (PII scrubbed).
- Performance budget: LCP < 2.5 s on 4G for the home and service pages; route-level code splitting; images via next/image or responsive `srcset`.

## Customer site (`apps/web`, Next.js App Router)
- SSG/ISR for home, services list/detail (with JSON-LD `Dentist`/`MedicalBusiness` + `Service`, sitemap, robots, hreflang), facilities (map: Leaflet + OpenStreetMap, which is free; no Google Maps), blog (from CMS).
- Client components for booking (service → facility → dentist optional → date → slot → hold with a visible countdown → login if needed → payment), cart/checkout, account area (profile, sessions & devices, 2FA setup with recovery codes, appointments with cancel/reschedule per policy, orders, reviews, my data export/deletion requests, notification preferences), chat widget.
- Nonce-based strict CSP, no inline scripts, third-party scripts (maps, OAuth SDKs) allow-listed.

## Admin (`apps/admin`, Vite SPA)
- Layout with a facility switcher, role-aware navigation (UI derived from the permissions returned by `/me`), command palette.
- Dashboard (KPIs + charts per period), appointments board (day/week calendar per dentist/chair, drag-to-reschedule calling the API, live updates via socket), patients + dental chart editor (interactive FDI tooth chart, revision timeline, conflict handling on stale version), services, staff & shifts (calendar editor), orders/payments/refunds, accounts & roles, facilities, settings, chat inbox, audit log viewer, data-request queue.
- Tables: server-side pagination/sort/filter, CSV export (permission-gated, audited).

## Tests
Component tests (Vitest + Testing Library) for complex widgets (tooth chart, slot picker, countdown). **Playwright E2E** for critical journeys: register → verify → login with 2FA; book → hold → pay (mocked provider) → confirmed; staff check-in → complete → patient sees the record; chat round trip; a user cannot reach admin routes or data. Axe accessibility checks in Playwright. Lighthouse CI budget on the web app.

## Done when
All screen rows in the parity checklist are ✅, E2E is green in CI, and Long has approved after a click-through demo (screenshots/GIFs in the PR).
