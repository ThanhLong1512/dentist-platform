# Phase 0 — Legacy audit, secret cleanup, feature inventory

Read `CLAUDE.md` first. This phase writes **no new application code**. Its outputs are the foundation for every later phase.

## Goal
1. Make the legacy repos safe to keep public.
2. Produce a verified security audit of the legacy system.
3. Produce the feature-parity checklist that defines "done" for the rewrite.

## Tasks

### 0.1 Secrets (the only phase allowed to touch legacy repos)
- Scan both legacy repos, **including full git history**, with `gitleaks` (and `trufflehog` if available). List every secret found: file, commit, type.
- Known: `config/paymentConfig.js` in BE-Dentist hardcodes MoMo `accessKey`/`secretKey`, ZaloPay `key1`/`key2` and VNPay `secureSecret`, plus ngrok URLs in `services/paymentService.js`.
- Write `docs/runbooks/secret-rotation.md`: for each secret, where to rotate it (MoMo, ZaloPay, VNPay, Google OAuth, Facebook app, Twilio, Gmail app password, Cloudinary, Sentry DSN, AWS KMS, JWT signing keys, DB passwords).
- Prepare (do **not** run) the exact `git filter-repo` commands to purge the secrets from history, plus the force-push steps. Long runs them himself after rotating the secrets.

### 0.2 Security audit
Verify each finding below in the legacy code (confirm or refute it, with `file:line`). Then hunt for more, at least through the OWASP Top 10 and the API Security Top 10. Output `docs/security/legacy-audit.md` as a table: ID · severity (Critical/High/Medium/Low) · CWE · location · description · exploit scenario · how v2 prevents it (which phase/control).

Findings already reported (verify each one):

**Reported by Long**
- L1 Hardcoded payment secrets and localhost/ngrok URLs (`config/paymentConfig.js`, `services/paymentService.js`).
- L2 CORS allows any origin with credentials: `config/corsOption.js` returns `callback(null, true)` even when `isAllowed` is false; `index.js` has `app.options("*", cors())`.
- L3 Validation missing on auth, account, order, employee, review and shift routes.
- L4 Access token stored in localStorage (`FE src/utils/authStorage.js`) and returned in the JSON body.
- L5 `logout` only deletes the session/cookies when `!user` (inverted condition); `register` sends SMS to a hardcoded phone number.
- L6 Rate-limit key taken from the raw `X-Forwarded-For` header (`index.js`), so it can be bypassed.

**Found during review**
- R1 **Password reset with no proof of ownership.** The OTP is generated in the browser (`FE src/pages/ForgotPassword.jsx`, `Math.random`) and checked client-side. `POST /users/reset_password` changes the password for any email. `POST /users/send_recovery_email` sends caller-supplied HTML/OTP to any recipient, so it works as an open mail relay for phishing.
- R2 **Forged payments.** The MoMo and VNPay callbacks (`handleMoMoCallback`, `handleVnPayCallback` in `services/paymentService.js`) do not verify signatures. `totalPrice` comes from the client body in `controllers/paymentController.js`. The callback amount is never compared with the expected amount.
- R3 **Broken access control / privilege escalation (confirmed by reading the code).** `PATCH /accounts/:id` allows role `user` and calls `factory.updateOne`, which runs `Model.findByIdAndUpdate(req.params.id, req.body, { runValidators: true })` with **no field allowlist and no ownership check** (`controllers/handlerFactory.js:73-78`). Effects:
  - (a) Any logged-in user can send `{"role":"admin"}` for their own ID. The enum validator accepts it, and after re-login the JWT carries `role: admin`, giving full admin access.
  - (b) The user can edit **any other account** (email, name, `require_2FA`, `isLocked`, `googleID`). Changing a victim's email to the attacker's leads to takeover.
  - (c) Sending `password` writes it **unhashed**, because `findByIdAndUpdate` skips the `pre("save")` hash hook. The victim can no longer log in.

  `GET /accounts` (`factory.getAll`) lets any user list all accounts. Also note `accountSchema.pre(/^find/)` filters out `isLocked` accounts, so the lock check inside `login` is dead code. Write a non-destructive proof-of-concept against a local legacy instance (docker compose + seed data) to demonstrate (a); never run it against a deployed instance. Patients, dental records and orders routes allow role `user` to list/get/update/delete **any** record (no ownership check). `POST /orders` uses `factory.createOne` with client-supplied price/status. `updateMyAccount` lets a user change their password without `currentPassword` (the check only runs when that field is sent) and lets them toggle `isLocked`.
- R4 **Unauthenticated patient search.** `routes/searchRoutes.js` has no auth on `/search/patients` and `/search/appointments`. Elasticsearch runs with `xpack.security.enabled=false`, and ES, Mongo and Redis ports are published in `docker-compose.yml`.
- R5 **Predictable passwords for OAuth accounts.** Google sign-up sets `password = email + GOOGLE_CLIENT_ID`. The client ID is public, so anyone can log in with email + password to any Google-created account. The Facebook flow has the same pattern, references an undefined `normalizedEmail`, queries the wrong field name (`faceBookID` vs `facebookID`), and never verifies that the token was issued for this app.
- R6 **2FA not enforced.** Full tokens are issued before the 2FA check, and no middleware reads `is_2fa_verified`. The TOTP secret is stored in plaintext and `get2FA_QRCode` returns it again even after 2FA is enabled.
- R7 **Socket.IO has no authentication.** Any client can `addUser` with any userID and `role: "admin"`, join `dashboard:staff`, and receive every chat message and appointment payload. `sendMessage` trusts the client's `senderID`, and socket CORS accepts every origin.
- R8 Token lifetimes: access 10 days, refresh 30 days, no rotation or revocation. Refresh does not re-check lock status or session. The session is keyed by `user-agent`.
- R9 No brute-force protection on login/OTP. A locked account returns 404 (information leak plus wrong semantics).
- R10 Chat upload accepts 20 MB with no type check (`routes/messageRoutes.js`).
- R11 CI/CD: `docker login -p` on the command line, `:latest` tags, unpinned `node:alpine` base image, `npm install` instead of `npm ci`, container runs as root, no tests or scans in the pipeline.
- R12 Dependency hygiene: `xss-clean` (deprecated), `aws-sdk` v2 (end of support), npm packages `crypto` and `stream` (bogus shims), the self-dependency `"be-dentist": "file:"`, `dotenv@7`, `moment`.
- R13 Data model: orders store service refs without a price snapshot. Times are stored as `"HH:mm"` strings and weekdays as English strings. Autopopulate `pre(/^find/)` hooks cause N+1 queries.

### 0.3 Feature inventory → `docs/feature-parity.md`
- One row per legacy endpoint (method, path, auth today, role today, purpose, target v2 module, v2 endpoint, status ☐).
- One row per FE screen/route (customer + admin), with the APIs it calls.
- One row per background job / socket event.
- Mark dead code and duplicates (e.g. root `socket.js` vs `providers/socketProvider.js`) as "drop", with a reason.

### 0.4 Domain notes → `docs/domain.md`
Capture the business rules hidden in code: slot generation (shift hours, breaks, `slotIntervalMinutes`, service duration + buffer), hold TTL from settings, appointment status transitions, deposit/VAT calculation, review rating aggregation, reminder offsets. These become test cases later.

## Deliverables
- `docs/security/legacy-audit.md`, `docs/runbooks/secret-rotation.md`, `docs/feature-parity.md`, `docs/domain.md`, `docs/progress.md`
- The first draft of `docs/case-study.md` ("Before" section: legacy architecture and the most important findings, written for a reader who is evaluating Long as an engineer)
- A short message to Long **in Vietnamese** with: the top 5 risks, what he must do by hand (rotate keys, run the history purge, take the legacy deployment offline or restrict it), and any open questions.

## Done when
Every finding is confirmed or refuted with evidence, every legacy route appears in the parity checklist, and Long has approved.
