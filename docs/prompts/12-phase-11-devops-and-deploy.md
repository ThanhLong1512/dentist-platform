# Phase 11 — Containers, CI/CD, free hosting, observability, backups

Read `CLAUDE.md` (§8 zero budget especially), audit finding R11, and the legacy `Dockerfile`s, `docker-compose*.yml`, `.github/workflows/cicd.yml` and `vercel.json` first.

## Constraint
**$0/month.** Before recommending any provider, check its *current* free-tier terms on the official site and record the date checked in `docs/hosting.md`. Free tiers change and some get withdrawn.

## Step 1 — Hosting decision (an ADR; Long chooses)
Compare at least these options in a table: RAM/CPU, always-on vs sleeps, WebSocket support, background worker support, persistent disk, requires a credit card, reclaim/suspension risk, vendor lock-in.
- **A. One always-free VM** (e.g. an "Always Free" ARM instance from a major cloud) running the whole Docker Compose stack behind Caddy. Default candidate: it runs the API, worker, sockets, DBs and cron with no sleep.
- **B. Free managed tiers**: frontends on a static/edge host, API on a free container host, Postgres / Mongo / Redis on free managed tiers. Check carefully whether background workers, WebSockets and BullMQ's Redis command volume fit the free limits.
- **C. Hybrid**: frontends on a free static/edge host (with an `/api/*` rewrite to the API), backend + DBs on option A.
- **D. Local + tunnel for demos**: run on Long's own machine with a free tunnel only during interviews. This is the fallback if A is unavailable.

Domain: use a free subdomain (the hosting provider's subdomain or a free dynamic-DNS name) unless Long buys one later. All configs must keep working when only the hostnames change.

## Step 2 — Build & ship
- **Images**: multi-stage Dockerfiles per app, `pnpm deploy --prod` / Turborepo prune, base image pinned by digest, **multi-arch (amd64 + arm64)** because free VMs are often ARM, non-root user, read-only root filesystem where possible, `HEALTHCHECK`, no dev dependencies, SBOM generated (syft), scanned (Trivy; fail on High/Critical with a fix available), signed (cosign keyless).
- **Registry**: GHCR (free for public repos). Tags = git SHA + semver release; never deploy `:latest`.
- **CI/CD** (GitHub Actions, free minutes for public repos):
  - PR: all quality and security gates.
  - main: build → scan → push → deploy (with a manual approval via GitHub Environments if Long wants a staging step; with one free VM, staging can be a second compose project with lower limits, or skipped with a reason).
  - Deploy over SSH with a restricted deploy user. **No self-hosted runner** on the production host, because a runner there can execute PR code. `docker compose pull && up -d` with health-gated rollout. DB migrations run as a separate one-off job before the new version. Rollback = redeploy the previous SHA; migrations follow expand/contract so rollback is safe.
  - Secrets: GitHub Environments → an env file on the server with `0600` permissions (or SOPS + age; justify). Never put secrets on a command line or in logs (`docker login --password-stdin`).
- **Edge**: Caddy (automatic Let's Encrypt TLS) as reverse proxy, security headers, request size limits, real-IP config matching `trust proxy`. Optional free CDN/WAF proxy in front if a domain is available.
- **Host hardening**: SSH keys only, no root login, firewall (only 80/443 + SSH), unattended security upgrades, fail2ban. DB/Redis ports are never published. Memory limits per container so the stack fits ≤ 4 GB.

## Step 3 — Operate for free
- **Observability**: pino JSON logs, OpenTelemetry traces, Prometheus metrics. Choose either free-tier SaaS (Grafana Cloud / Sentry / an uptime monitor) **or** a light self-hosted set (Prometheus + Grafana + Loki in compose with tight memory limits). Justify by RAM budget. Dashboards: API latency/error rate, queue depth, booking conversion, payment success rate (sandbox). Alerts: error rate, IPN signature failures, refresh-token reuse spikes, backup failures, disk usage, sent to email or a free chat webhook.
- **Backups & DR**: nightly `pg_dump` + `mongodump`, encrypted with age, shipped to a free off-site object storage tier, rotated to stay within the free quota. **A monthly restore drill script** that restores into a scratch compose project and runs smoke tests. RPO/RTO in `docs/runbooks/disaster-recovery.md`.
- **Public demo safety**: demo mode with synthetic data only, demo accounts per role, a nightly reset job, outbound email/SMS disabled or redirected to a sink, and a banner saying "Demo — do not enter real health data".
- **Runbooks**: deploy, rollback, rotate secrets/keys (JWT kid rotation, encryption key version bump), restore, provider-suspension recovery (how to move to option D within an hour), incident response + breach notification steps (from `docs/security/privacy.md`).

## Done when
`docs/hosting.md` + ADR are approved by Long; a push to main deploys automatically; rollback and a restore drill have been demonstrated; the live demo URL and demo accounts are in the README; and the monthly cost is $0.
