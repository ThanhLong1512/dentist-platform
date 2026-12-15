# Phase 3 — Identity, sessions, 2FA, OAuth and authorization

Read `CLAUDE.md` §5, `docs/security/legacy-audit.md` (R1, R3, R5, R6, R8, R9, L4–L6) and the legacy `controllers/authController.js`, `middlewares/auth*.js` and `rbacMiddleware.js` first.

## Goal
Build the most security-critical module properly. Everything later depends on it.

## Endpoints (adjust names in the plan; keep them RESTful under `/api/v2`)
Register · verify email · login · logout (current session) · logout all · refresh · me · list/revoke my sessions · change password (requires current password + step-up) · forgot password (always returns 202) · reset password (token) · 2FA enroll start (returns otpauth URI/QR **once**) · 2FA enroll confirm (returns recovery codes **once**) · 2FA verify (login challenge) · 2FA disable (step-up) · regenerate recovery codes · Google login · Facebook login · link/unlink identity · admin: list/lock/unlock accounts, assign roles, force logout.

## Requirements
- Everything in CLAUDE.md §5 Authentication + Authorization.
- Login state machine: `credentials_ok → (mfa_required ? mfa_pending : active)`. An `mfa_pending` session can only call the 2FA verify endpoint and logout.
- Refresh token rotation with **reuse detection**: if a rotated token is reused, revoke the whole family, write an audit event and email the user.
- On password change/reset, 2FA change or account lock: revoke the other sessions immediately. Access tokens are short-lived; also keep a per-account `token_version` that the guard checks from a Redis cache.
- Emails (verification, reset, new-device login, 2FA changes) through a `MailerPort`: SMTP adapter (Mailpit in dev; Gmail app password or a free transactional tier in prod, per CLAUDE.md §8). Templates in React Email or MJML, localised. **Never accept HTML or recipients from the client.**
- SMS through an `SmsPort` (Twilio adapter kept, plus a no-op/dev adapter). Send no SMS on register unless a feature flag is on, and only to the user's own verified number.
- Legacy password migration: accept a bcrypt hash and rehash to argon2id on the next login (covered by tests).
- Authorization: global `AuthGuard` + `PoliciesGuard` (CASL). Define abilities per role in one place. Ownership checks use the authenticated `accountId`, never IDs from the body. Staff abilities are scoped by facility.
- Rate limits (Redis store): login 5/min per account + 20/min per IP, forgot-password 3/hour per email, 2FA verify 5 per challenge then lock the challenge.
- No account enumeration: identical response bodies and similar timing for "unknown email" vs "wrong password", on register (send an email instead of returning a 409), and on forgot password.
- Socket.IO handshake auth helper (used in Phase 8): accept either the first-party session cookie or a **short-lived (≤ 60 s), single-use socket ticket** issued by `POST /realtime/ticket` (stored hashed in Redis). The ticket keeps realtime working when the API is on a different site from the frontend (CLAUDE.md §8).

## Tests (required)
- Unit: password policy, state machine, token rotation and reuse detection, CASL abilities per role.
- Integration (Testcontainers): every endpoint, happy path + abuse cases. Each legacy finding gets a **regression test named after its ID** (e.g. `R1: reset password requires a valid server-issued token`).
- Security headers and cookie flags asserted in tests (`HttpOnly`, `Secure`, `SameSite`, `__Host-`).

## Done when
All tests are green, `docs/security/auth.md` explains the flows with sequence diagrams (Mermaid), the related findings in `legacy-audit.md` are marked as fixed with the test name, and Long has approved.
