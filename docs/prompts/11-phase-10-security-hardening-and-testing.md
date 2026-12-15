# Phase 10 — Security verification and hardening

Read `CLAUDE.md` §5–6 and `docs/security/` first. Act as an **independent security reviewer**: assume earlier phases made mistakes.

## Goal
Evidence, not claims, that the system meets OWASP ASVS 5.0 Level 2 for the areas in scope.

## Tasks
1. **Threat model** (`docs/security/threat-model.md`): STRIDE per container and per critical flow (auth, booking + payment, clinical data access, chat, admin). Data-flow diagram in Mermaid. Each threat maps to a mitigation + the test that proves it.
2. **ASVS checklist** (`docs/security/asvs-l2.md`): each relevant requirement → status (met / partial / N/A) → evidence (file, test, config). Fix every "partial" that is High severity or above in this phase; log the rest in the backlog.
3. **Authorization matrix test**: generate from the OpenAPI spec + CASL rules a test that calls **every** endpoint as anonymous, patient (own / other), receptionist, dentist (own facility / other), accountant and admin, and asserts the expected status. Fail CI on any endpoint without an explicit expectation.
4. **Automated scanning in CI**: OWASP ZAP baseline against the docker-compose stack (API + web + admin); Semgrep (or CodeQL extended) rules; Trivy on images; OSV-Scanner on lockfiles; gitleaks. Triage results in `docs/security/findings.md`.
5. **Abuse tests**: brute force, credential stuffing simulation, enumeration timing check, CSRF from a foreign origin, CORS from a non-allow-listed origin, mass assignment (send `role`, `price`, `status`), IDOR across patients/orders, oversized and polyglot uploads, NoSQL/SQL injection probes, XSS in chat/reviews/CMS (output encoding + CSP), webhook forgery and replay, socket room hijack, and timezone edge cases in booking.
6. **Headers and TLS**: verify CSP, HSTS, COOP/COEP where applicable, Referrer-Policy and Permissions-Policy on all three hosts; target the Mozilla Observatory and securityheaders.com top grade (documented results).
7. **Secrets and config review**: no secret in the repo, images or build logs. The production config refuses dev defaults. Least-privilege DB users (migrator vs app vs read-only reporting; Mongo audit user insert-only).
8. **Resilience**: timeouts on every outbound call (payments, email, SMS, storage), circuit breaker / retry with backoff + jitter, bulkheads for queues, graceful degradation when Redis or Mongo is down (documented behaviour + tests).
9. **Close out** `legacy-audit.md`: every row says fixed (with a test) or accepted risk (with a reason, approved by Long).

## Done when
CI runs all scanners, there is no open Critical/High finding, the ASVS doc is complete, and Long has approved.
