# Phase 1 — Architecture decisions and monorepo scaffold

Read `CLAUDE.md`, `docs/feature-parity.md` and `docs/domain.md` first.

## Goal
Get an empty but production-shaped monorepo where every app boots, every quality gate runs in CI, and the key decisions are written down.

## Tasks

### 1.1 ADRs (`docs/adr/`), each short: context · options considered · decision · consequences
1. Modular monolith on NestJS (vs microservices)
2. Polyglot persistence: Postgres as system of record + Mongo for messaging/audit/CMS/raw webhooks (use the table in CLAUDE.md §4)
3. Transactional outbox for cross-store consistency
4. Auth: short-lived asymmetric JWT + rotating opaque refresh token in HttpOnly cookies + CSRF
5. Shared zod contracts + OpenAPI-generated client
6. PostgreSQL full-text search (`unaccent` + `pg_trgm`) instead of Elasticsearch, behind a `SearchPort` (reason: $0 budget, one fewer service)
7. Next.js for the customer site, Vite SPA for admin
8. Domain topology under a $0 budget (CLAUDE.md §8): frontends call the API same-origin via `/api/*` rewrite/proxy so auth cookies stay first-party even on free hosting subdomains; Socket.IO uses a short-lived ticket. Compare with the "own domain + subdomains" option for later.
9. pnpm + Turborepo monorepo

### 1.2 Scaffold
- Layout exactly as in CLAUDE.md §3. Node: current Active LTS (check the date; pin it in `.nvmrc` and `engines`). pnpm pinned via `packageManager`.
- `apps/api`: NestJS with Fastify adapter (or Express, justify in an ADR), global zod validation pipe, Problem Details exception filter, config module with zod env schema, pino logger with redaction + request ID, Helmet, CORS from config, global auth guard stub (deny by default) + `@Public()`, `/health/live` + `/health/ready` (Terminus checking PG, Mongo, Redis), OpenAPI generation, graceful shutdown.
- `apps/worker`: NestJS standalone context with BullMQ connected and one sample processor.
- `apps/web`: Next.js App Router + TypeScript + Tailwind + shadcn/ui + next-intl (vi/en/zh) + strict nonce-based CSP middleware.
- `apps/admin`: Vite + React + TypeScript + React Router + TanStack Query v5 + Tailwind + shadcn/ui + i18n. Drop MUI, Bootstrap, styled-components, jQuery and Redux unless a strong need appears.
- `packages/contracts`, `packages/api-client` (orval or openapi-typescript, generated in the build pipeline), `packages/ui`, `packages/config`.
- `infra/docker-compose.dev.yml`: postgres, mongo (replica set of 1, so transactions/change streams work), redis, mailpit (dev SMTP), minio (S3-compatible storage). Every service has auth enabled, binds to localhost only, and has a memory limit (the total stack must fit the ≤ 4 GB target in CLAUDE.md §8).
- Tooling: ESLint (typescript-eslint strict + security plugin), Prettier, Husky + lint-staged + commitlint, gitleaks pre-commit, Vitest, Testcontainers base helpers, `.editorconfig`, `.env.example` for every app (no real values).

### 1.3 CI skeleton (GitHub Actions)
- On PR: install (frozen lockfile) → lint → typecheck → unit + integration tests → build → gitleaks → CodeQL → OSV-Scanner / `pnpm audit` → dependency-review. Use Turborepo caching.
- Renovate config (grouped, weekly, auto-merge only patch-level devDependencies).
- Pin actions by commit SHA, set least-privilege `permissions:`.

### 1.4 Docs
- `README.md`: what it is, architecture diagram, 5-minute quick start.
- `docs/architecture.md`: C4 context + container diagrams (Mermaid), module map, data ownership table.

## Done when
`docker compose up` + `pnpm dev` boots all four apps, health checks pass, CI is green on the scaffold PR, and Long has approved the ADRs.
