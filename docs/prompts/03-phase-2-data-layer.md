# Phase 2 — Data model (PostgreSQL + MongoDB)

Read `CLAUDE.md` (§4 especially), `docs/domain.md` and the legacy `models/` folder first.

## Goal
Design and migrate the v2 schemas. Fix the legacy modelling problems instead of porting them.

## Tasks

### 2.1 PostgreSQL (Prisma)
Design tables for everything Postgres owns (CLAUDE.md §4). Requirements:
- UUIDv7 primary keys, `created_at` / `updated_at` everywhere, soft delete only where the domain needs it (patients, services); everything else uses real FKs with explicit `ON DELETE` behaviour.
- **Identity**: `accounts` (email unique case-insensitive via `citext`, `password_hash` nullable for OAuth-only accounts, `status`, `email_verified_at`), `account_identities` (provider, provider_user_id, unique pair), `sessions` (refresh token family, hashed token, device label, IP, user agent, `mfa_level`, `revoked_at`), `mfa_factors` (encrypted TOTP secret), `recovery_codes` (hashed), `password_reset_tokens` (hashed, expires, used_at), `roles`, `permissions`, `account_roles` (optionally scoped to a facility).
- **Clinic & staff**: `facilities` (chairs as rows in a `chairs` table, not a count), `settings` (typed columns, one row per facility + a global row), `employees` (linked to an account when the employee logs in; many-to-many with services), `shift_templates` (weekday as int 0–6, `time` columns, breaks as a child table), `schedule_exceptions` (leave, holidays).
- **Catalog**: `services` (price as integer VND, duration, buffer, active flag, slug, i18n fields), `reviews` (one per account per service, only allowed after a completed appointment), materialised rating aggregates.
- **Scheduling**: `bookings` with a single `kind` column (`hold` | `appointment`) **or** two tables sharing an exclusion constraint. Design it so double booking is **impossible at the DB level**: `EXCLUDE USING gist (dentist_id WITH =, tstzrange(starts_at, ends_at, '[)') WITH &&) WHERE (status IN (...active statuses...))`, plus the same for `chair_id`. Explain in an ADR how expired holds are released (the expiry job flips the status, and the booking transaction expires stale holds before inserting). `appointment_status_history` table.
- **Commerce & payments**: `carts`, `cart_items`, `orders` (number, status machine, totals, VAT, deposit), `order_items` (**price snapshot**: name, unit price, qty), `payment_intents` (provider, amount, currency, status machine, idempotency key, provider ref, expires_at), `payment_attempts`, `refunds`.
- **Patients**: `patients` (linked account optional, so walk-ins are possible; encrypted columns for sensitive fields; blind index for phone), `consents`, `dental_charts` (current tooth state as JSONB validated by a zod schema, plus a version number), `dental_chart_revisions`, `treatment_sessions`, `procedures`, `prescriptions` (encrypted notes).
- **Infra**: `outbox` (id, aggregate, event type, payload, created_at, processed_at, attempts), `idempotency_keys`.
- Add indexes for every real query in `docs/feature-parity.md`. Justify unusual ones in comments.

### 2.2 MongoDB
Collections with JSON-schema validators + indexes, created via versioned migration scripts:
- `conversations` (participants as PG UUIDs, facility, last message snapshot), `messages` (conversationId + createdAt index; attachments as storage keys, not URLs)
- `notifications` (recipient, type, payload, readAt; TTL for old read items)
- `audit_events` (actor, action, resource, resourceId, facility, ip, userAgent, reason, at, `prevHash`, `hash`). **Append-only**: the app DB user has insert/find only, no update/delete.
- `payment_webhooks_raw` (provider, headers, body, receivedAt, signatureValid, processedAt; TTL per retention policy)
- `cms_pages`, `blog_posts` (i18n, status, publishedAt, slug unique)

### 2.3 Repositories & encryption
- Repository interfaces in the domain layer, Prisma/Mongoose implementations in infrastructure.
- A `CryptoService` with envelope encryption (AES-256-GCM, a data key per record or per table, master key via a `KeyProvider` interface: `LocalKeyProvider` for dev, `AwsKmsKeyProvider` using AWS SDK v3 for prod). Key rotation supported via a `key_version` column.
- Prisma client extension (or explicit mappers) that encrypts/decrypts the marked fields transparently, with tests proving ciphertext at rest.

### 2.4 Seed data
Seed scripts for dev with **synthetic** data only (faker, Vietnamese locale): one admin, staff in every role, 2 facilities, services, shifts, patients, appointments in the past and future. Never import the legacy `data/*.json` blindly; review it first.

## Done when
Migrations apply from zero on a clean DB, the seed works, integration tests prove that (a) the exclusion constraint rejects overlapping bookings, (b) encrypted columns are unreadable in raw SQL, (c) the audit collection rejects update/delete for the app user, and Long has approved the ER diagram (Mermaid) in `docs/architecture.md`.
