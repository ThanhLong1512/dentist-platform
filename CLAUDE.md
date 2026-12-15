# CLAUDE.md — Dental Clinic Platform (v2 rewrite)

> Put this file at the root of the new monorepo as `CLAUDE.md`. Every phase prompt assumes it is loaded.

## 1. Who you are working with
- Owner: Long, a developer upgrading a project he built as a student. He has written NestJS and TypeScript before: skip tutorials on the basics and explain **decisions and trade-offs**, not syntax.
- Goals, in order:
  1. **Improve the project to production grade**: secure enough to hold real patient data.
  2. **Win job opportunities**: a senior engineer or hiring manager reading the repo should see deliberate architecture, tests, docs and security within 10 minutes. Every non-obvious decision gets a short ADR or a 2–3 line rationale in the PR description. Keep `docs/case-study.md` up to date (see §9).
- **No deadline.** Long works on this in spare time, sometimes with weeks between sessions. Keep phases small and resumable, keep `main` always green and deployable, and keep `docs/progress.md` updated (see §7).
- **Budget is $0.** See §8. Never introduce something that needs a paid plan without saying so, and always offer a free alternative.
- **Talk to Long in Vietnamese.** Write all code, comments, commit messages, docs and ADRs in English.
- Long already agreed to the target stack below. Do not re-ask about it. When something is not covered here, propose a default with a one-line reason, then continue. Only stop to ask when a choice is costly to reverse.

## 2. Legacy system (read-only reference)
- Legacy BE: `https://github.com/ThanhLong1512/BE-Dentist`. Express 4, CommonJS JS, Mongoose 8, Redis + BullMQ, Elasticsearch, Socket.IO, Joi. About 122 routes in 18 groups under `/api/v1/*`.
- Legacy FE: `https://github.com/ThanhLong1512/FE-Dentist`. React 18 + Vite 4, JSX, Redux Toolkit, React Query v4, MUI + Bootstrap + Tailwind + styled-components, socket.io-client, locales vi/en/zh.
- Clone them into `legacy/` (git-ignored) or a sibling folder. **Never modify the legacy repos** unless a phase prompt says so explicitly (Phase 0 only).
- The legacy code is the **functional spec**, not the design spec. Keep behaviour and features. Do not copy its structure, naming or security mistakes.

### Functional scope that must reach parity
Customer site: home, service catalog + detail + reviews, search, booking by available slot with a temporary hold (TTL), shop + cart + checkout, payments (COD, MoMo, ZaloPay, VNPay), account (profile, appointments, orders, reviews), realtime chat with staff, register/login/forgot password, Google + Facebook login, TOTP 2FA, facilities with map, blog/contact pages, i18n vi/en/zh, dark mode.
Admin (`/admin`): dashboard with stats/charts (revenue, appointments, reviews by period), patients, dental records (FDI tooth chart, medical history, treatment sessions, prescriptions), services, shifts (breaks, slot interval), employees, appointments (status workflow: scheduled → checked_in → in_progress → completed / cancelled / rescheduled, with history), orders, accounts (lock/unlock), facilities (chairs, geo), clinic settings (hold TTL, buffer, max advance days, cancel window, deposit %, VAT %, payment toggles), chat inbox.
Background: appointment reminders (1 day / 2 hours), hold expiry, slot cache, search indexing.

`docs/feature-parity.md` is the checklist of every legacy route and screen. Create it in Phase 0 and keep it updated in every PR.

## 3. Target architecture

**Monorepo**: pnpm workspaces + Turborepo, TypeScript `strict` everywhere, one shared ESLint/Prettier/tsconfig base.

```
apps/
  api/        NestJS (latest stable), modular monolith, REST /api/v2 + Socket.IO gateway
  worker/     NestJS standalone app: BullMQ processors, cron, outbox relay
  web/        Next.js (App Router), customer site, SSR/SSG for SEO pages
  admin/      React + Vite + TypeScript SPA, staff back-office
packages/
  contracts/  zod schemas + inferred types shared by API and frontends (single source of truth)
  api-client/ typed client generated from the API's OpenAPI spec
  ui/         shared design tokens / components (Tailwind + shadcn/ui)
  config/     eslint, tsconfig, prettier presets
infra/        docker compose (dev/prod), Caddy config, backup scripts
docs/         adr/, architecture.md, security/, runbooks/, feature-parity.md
```

**Backend style**: modular monolith with clear bounded contexts: `identity`, `access` (roles/permissions), `clinic` (facilities, settings), `staff` (employees, shifts), `catalog` (services, reviews), `scheduling` (availability, holds, appointments), `commerce` (cart, orders), `payments`, `patients` (patients, dental records, consents), `messaging` (chat, notifications), `search`, `audit`, `reporting`.
- Inside each module: controller → application service (use cases) → domain → repository interfaces → infrastructure adapters. Modules talk through exported services or domain events, never through each other's repositories.
- Validation: `nestjs-zod` with schemas from `packages/contracts`. Global pipe strips unknown fields. Every endpoint validates params, query and body.
- Errors: one global exception filter returning RFC 9457 Problem Details. Never leak stack traces or DB errors.
- Config: `@nestjs/config` + a zod-validated env schema. The app refuses to boot if config is invalid. No hardcoded URLs or secrets anywhere.
- API docs: OpenAPI generated from code, served only in non-production or behind admin auth.
- Time: store `timestamptz` in UTC. Clinic timezone is `Asia/Ho_Chi_Minh`, used only for presentation and slot generation. Use `date-fns` / `date-fns-tz`, no `moment`.
- Money: integer VND (`bigint` / `Int`), never floats. Prices are always computed on the server.

## 4. Polyglot persistence: PostgreSQL + MongoDB (both are required)

Long wants both. Each store owns a clear kind of data. **No entity lives in both.**

| Store | Owns | Why |
|---|---|---|
| **PostgreSQL** (Prisma) — system of record | accounts, identities (OAuth links), sessions/refresh-token families, roles & permissions, facilities, settings, employees, shifts & schedules, services, reviews, patients, consents, dental records (tooth chart as versioned JSONB + relational sessions/prescriptions), holds & appointments, carts/orders/order items (price snapshot), payments & payment attempts, outbox | Needs transactions, foreign keys, unique and exclusion constraints (no double booking), and consistent money flows |
| **MongoDB** (Mongoose via `@nestjs/mongoose`) | chat conversations & messages, in-app notification inbox, audit log (append-only, hash-chained), raw payment-gateway webhook payloads (archive), CMS content (blog posts, home page blocks) | High-volume append-mostly or schemaless documents; TTL/retention indexes; no cross-entity transactions needed |
| **Redis** | cache (slot availability), BullMQ queues, rate-limit counters, Socket.IO adapter, short-lived OTP / idempotency keys | Ephemeral, never the only copy of business data |
| **PostgreSQL full-text search** (replaces Elasticsearch) | search for services, patients (staff only), appointments: `tsvector` + `unaccent` + `pg_trgm` for Vietnamese without diacritics and fuzzy matching | Decided by Long: $0 and no extra service to run. No Meilisearch/Elasticsearch. Keep it behind a `SearchPort` interface for clean architecture |

Rules:
- Cross-store consistency uses the **transactional outbox**: write the Postgres change and an `outbox` row in one transaction. The worker relays it to Mongo (audit), search-vector refresh and BullMQ (notifications). Consumers are idempotent.
- References from Mongo to Postgres hold the Postgres UUID only, with no joins across stores.
- Every schema change ships as a migration (Prisma migrate for PG, versioned migration scripts for Mongo indexes/validators).
- Postgres IDs: UUIDv7. Never expose sequential IDs.

## 5. Security baseline (non-negotiable, OWASP ASVS 5.0 Level 2 as the yardstick)

**Authentication**
- Passwords: argon2id. Legacy bcrypt hashes are verified once and rehashed on next successful login. Min length 8, max 128. Reject known-breached passwords (HIBP k-anonymity range API, behind a feature flag).
- Sessions: short-lived access JWT (≤ 15 min, asymmetric ES256/EdDSA with `kid` for key rotation) plus an **opaque refresh token** stored *hashed* in Postgres. Rotate it on every refresh. Detect reuse per token family and revoke the whole family when reuse is seen.
- Tokens travel **only in cookies**: `HttpOnly; Secure; SameSite=Lax`, `__Host-` prefix where the topology allows. Never put tokens in a JSON body or localStorage.
- CSRF: double-submit token + strict `Origin`/`Referer` check on every state-changing request.
- Login/OTP brute force: per-account and per-IP limits (Redis), progressive delays, generic error messages, no account enumeration (same response for unknown email).
- Password reset: random 256-bit token generated **server-side**, stored hashed, single-use, expires in 15 min, delivered by email link. Revoke all sessions after the reset.
- 2FA (TOTP): secret encrypted at rest, 10 hashed one-time recovery codes, **enforced server-side** (a session is `mfa_pending` until verified and only reaches a 2FA endpoint). 2FA is **mandatory for all staff roles**. Step-up re-auth for sensitive actions (change email/password/2FA, export patient data, refund).
- OAuth (Google, Facebook): verify the ID token / `debug_token` audience matches our app ID. Require a verified email. Link to an existing account only after the user proves ownership of that account. OAuth-only accounts have **no password**.

**Authorization**
- Global guard, **deny by default**. Public endpoints opt out explicitly with `@Public()`.
- Roles: `admin`, `receptionist`, `dentist`, `accountant`, `patient`. Fine-grained permissions (e.g. `dental_record:read`) via CASL, plus **ownership checks** (a patient only sees their own records/orders/appointments) and **facility scoping** for staff.
- Every endpoint gets an authorization test, generated as a role × endpoint matrix (see Phase 10).
- Never accept `role`, `status`, `price`, `totalPrice`, `accountId`, `isLocked` or similar privileged fields from clients unless the endpoint is explicitly an admin mutation for that field.

**Data protection** (healthcare data under Vietnam's Decree 13/2023/ND-CP and the Personal Data Protection Law. Verify the current legal text; do not claim legal compliance, only document the controls.)
- Field-level encryption (AES-256-GCM, envelope keys; master key from a secret file/env by default, with an optional AWS KMS adapter because KMS costs money) for medical history, clinical notes, prescriptions, TOTP secrets and national ID if added. Searchable fields such as phone get a blind index (HMAC).
- Every read/write of a dental record or patient profile writes an audit event (who, what, when, from where, why) to the append-only audit log.
- Consent records (purpose, version, timestamp), data-export and deletion-request flows, and a retention policy doc. Medical records have legal minimum retention, so deletion means pseudonymisation where required.
- Logs: structured (pino) with PII redaction. No tokens, passwords, OTPs or health data in logs or error trackers.

**Platform**
- Helmet with a strict CSP (nonce-based on Next.js), HSTS, `frame-ancestors 'none'` on admin.
- CORS: exact-origin allowlist from config. Credentials only for those origins. No wildcard or regex for preview hosts in production.
- `trust proxy` set to the actual number of proxy hops. Rate limits keyed on the IP derived by the framework, never on a raw `X-Forwarded-For` header.
- Uploads: type checked by magic bytes, size limits per use case, re-encoded images (sharp), random object keys, served from object storage/CDN, never executable. Signed URLs for private files (X-rays, chat attachments).
- Payments: amount computed on the server from DB prices; a payment intent with a state machine; **verify the signature on every IPN** (MoMo, ZaloPay, VNPay); compare amount and currency with the intent; process idempotently; treat return URLs as UX only; run a reconciliation job.
- Socket.IO: authenticate the handshake with the same session cookie; the server decides rooms from the authenticated user, never from client payloads; per-event zod validation and rate limits.
- Secrets: env only, validated at boot, rotated by runbook. `gitleaks` runs in pre-commit and CI.
- Dependencies: lockfile committed, Renovate, `pnpm audit` / OSV-Scanner in CI, no abandoned packages (`xss-clean`, `aws-sdk` v2, the npm `crypto` package, etc.).

## 6. Quality bar
- Tests: unit (Vitest) for domain logic; integration tests with **Testcontainers** (Postgres, Mongo, Redis); API e2e with supertest; Playwright for critical user journeys; authorization matrix; concurrency test for booking; k6 smoke load test. Coverage ≥ 80% for `domain/` and `application/` layers.
- Every PR: lint, typecheck, tests, build and security scans are green. Do not disable rules or skip tests to get green; fix the cause or explain it in the PR.
- Observability: request IDs, OpenTelemetry traces, Prometheus metrics, Sentry (PII scrubbed), `/health/live` and `/health/ready`.
- Docs: `README.md` (5-minute local setup with `docker compose up` + `pnpm dev`), `docs/architecture.md` (C4 context/container diagrams in Mermaid), ADRs in `docs/adr/NNNN-title.md`, a runbook for deploy / rollback / secret rotation / restore from backup / incident response.

## 7. How to work
- Work **phase by phase**. Each phase prompt is in `docs/prompts/`. Do not start the next phase until Long approves the current one.
- Start each phase in plan mode: read the relevant legacy code, then show Long a short plan (scope, files, risks, open questions). Wait for "OK" before writing code.
- One branch per phase (`phase-N-short-name`) and Conventional Commits. When the phase is done, push the branch and give Long the PR title + description (what / why / how tested / security notes / follow-ups). **Do not open the PR yourself.**
- Never run destructive commands (dropping DBs, force-pushing, rewriting history, deleting cloud resources) without Long's explicit approval in that moment.
- If you find a bug or security issue outside the current phase, add it to `docs/security/findings.md` (or `docs/backlog.md`) and mention it. Do not silently fix it.
- Prefer boring, well-maintained libraries. Before adding a dependency, check maintenance status and licence and say why it's needed.
- **Resumability**: at the end of every session, update `docs/progress.md` with the current phase, what is done, what is in progress (branch name), the next concrete step, and open questions. At the start of every session, read it first. A phase may span several PRs, and each PR must leave `main` working.

## 8. Zero-budget constraint
Everything must run for **$0/month**. Free tiers change often, so verify current limits from official pages before recommending one, and note the date you checked.
- **Local first**: `docker compose up` must run the full system (all apps + Postgres, Mongo, Redis, Mailpit, MinIO) on a laptop. This is the primary way a recruiter or interviewer runs the project.
- **Hosting**: Phase 11 decides it (an always-free VM running Docker Compose is the default candidate). Design so the app also works when the frontends and the API are on **different sites** (e.g. `*.vercel.app` + another host). Browsers block third-party cookies, so the frontends must call the API **same-origin through a rewrite/proxy** (`/api/*`), and Socket.IO must authenticate with a short-lived single-use ticket obtained from a same-origin API call, not with cross-site cookies.
- **Paid services become optional adapters, off by default**: SMS (Twilio) → email + in-app notifications; AWS KMS → local master key; Google Maps → Leaflet + OpenStreetMap; Zalo ZNS → backlog with its cost noted; payment gateways → **sandbox only** (production merchant accounts need a registered business).
- **Free defaults**: email via a free transactional tier or Gmail SMTP app password (dev: Mailpit); object storage via a free S3-compatible tier or local disk volume; Sentry, uptime monitoring and log/metrics via their free tiers; GitHub Actions + GHCR (free for public repos).
- Keep the resource footprint small: the whole production stack should fit in **≤ 4 GB RAM**. Set memory limits per container.

## 9. Portfolio deliverables (job-search goal)
- `README.md` top section: one-paragraph pitch, live demo link + demo accounts per role (synthetic data, reset nightly), architecture diagram, tech stack badges, "what I'd do next".
- `docs/case-study.md`: legacy vs v2. Covers the problems found (link to the audit), key decisions (link the ADRs), hardest problems solved (e.g. double-booking prevention, payment IPN verification, refresh-token reuse detection), and measurable results (test count, coverage, p95 latency, Lighthouse score, security scan results). Write it so it can become a blog post or interview story.
- `docs/interview-notes.md`: 10–15 likely interview questions about this project, each with a short, honest answer that points to code.
- Clean, linear git history with meaningful Conventional Commits, because recruiters do read it.
