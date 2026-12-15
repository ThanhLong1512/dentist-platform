# Phase 4 — Clinic, catalog, staff, schedules, search

Read `CLAUDE.md`, `docs/feature-parity.md` and the legacy controllers/routes for facilities, settings, services, reviews, employees, shifts and search first.

## Goal
Port the "master data" modules with parity plus the improvements below. They are the building blocks of booking.

## Modules & requirements
- **clinic**: facilities (CRUD, chairs, geo, working hours, status), settings (global + per-facility override, typed and validated, change history in the audit log). Public read endpoints return only public fields.
- **catalog**: services (CRUD, slug, i18n name/summary/description, images via the storage module, active/inactive, duplicate), reviews (only after a completed appointment for that service; one per account per service; moderation flag; the aggregate is updated through a domain event, not a Mongoose post-hook).
- **staff**: employees (profile, specialties = services they can perform, linked account for login), shift templates (weekday, start/end, breaks, slot interval), schedule exceptions (leave/holiday). Batch shift creation like legacy `/shifts/batch`.
- **storage**: an `ObjectStoragePort` with S3-compatible (MinIO dev / R2 / S3 prod) and Cloudinary adapters. Upload pipeline: magic-byte check → size limit → sharp re-encode + strip EXIF → random key. Public assets go through a CDN URL, private ones use signed URLs.
- **search**: a `SearchPort` with a PostgreSQL adapter. Generated `tsvector` columns + GIN indexes, with `unaccent` so "nho rang" finds "nhổ răng", and `pg_trgm` for typos/partial phone and name matches. Covers services (public), patients and appointments (staff only; facility filter enforced server-side; search only over lookup fields such as name, phone blind index and code, never health data). Ranking + highlight. A benchmark with 50k synthetic patients is documented in the PR.
- **cms**: blog posts and home page blocks in Mongo with admin CRUD and public read (needed for the Next.js site in Phase 9).
- List endpoints: cursor pagination, whitelisted sort/filter fields (replaces legacy `apiFeatures`), max page size.
- Caching: HTTP caching headers for public catalog GETs, Redis cache with event-based invalidation.

## Tests
CRUD + authorization matrix for each endpoint, validation edge cases, search permission tests (a patient can never search patients), and an upload test with a disguised file (e.g. an `.png` that is really HTML/SVG) to prove it gets rejected.

## Done when
Parity rows for these modules are ✅, tests are green, OpenAPI is updated, and Long has approved.
