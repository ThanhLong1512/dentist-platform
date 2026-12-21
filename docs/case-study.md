# Case Study — Upgrading Dental Clinic Platform (Legacy v1 → v2)

## Before: Legacy Architecture & Security Findings

### System Overview (v1)
The original platform was built as a student project across two separate repositories:
- **`BE-Dentist`**: Express 4 (CommonJS JavaScript), Mongoose 8 (MongoDB), Redis + BullMQ, Elasticsearch 8, Socket.IO, and Joi. Roughly 122 routes across 18 route groups under `/api/v1/*`.
- **`FE-Dentist`**: React 18 + Vite 4 (JSX), Redux Toolkit, React Query v4, mixing four UI libraries (MUI, Bootstrap, Tailwind, styled-components), `socket.io-client`, and `vi`/`en`/`zh` locales.

### Key Architectural & Security Problems Identified in Phase 0
1. **Authentication & Session Weaknesses (`R1`, `R5`, `R6`, `R8`, `L4`, `L5`):**
   - Password reset generated a 4-digit OTP in the browser (`Math.random()`), while `POST /api/v1/users/reset_password` accepted `{ email, password }` with zero token verification.
   - Tokens were stored in `localStorage`, valid for 10 days (access) / 30 days (refresh) with no rotation, and `logout` had an inverted `if (!user)` condition that left active sessions intact.
   - 2FA was not enforced server-side (`is_2fa_verified` was never checked in `authMiddleware`).
   - Google OAuth accounts were created with predictable passwords (`email + GOOGLE_CLIENT_ID`).
2. **Broken Access Control (`R3`, `R4`, `R7`, `A2`):**
   - `PATCH /api/v1/accounts/:id` allowed role `user` to call `handlerFactory.updateOne` with no ownership check or field allowlist, enabling trivial privilege escalation (`{"role":"admin"}`).
   - Patient, dental record, order, and message endpoints lacked ownership checks, and `/api/v1/search/patients` + `/api/v1/search/appointments` were completely unauthenticated.
   - Socket.IO had no handshake authentication and trusted client-supplied `role: "admin"` and `senderID`.
3. **Unverified Payment Callbacks (`R2`, `L1`):**
   - MoMo and VNPay callbacks did not verify HMAC signatures or status codes, and `totalPrice` was trusted from the client request body.
   - Payment gateway credentials and ngrok URLs were hardcoded in `config/paymentConfig.js` and `services/paymentService.js`.
4. **Data Modelling & Concurrency Gaps (`R13`, `domain.md`):**
   - Booking concurrency relied on Redis locks and keyspace expiry notifications instead of database-level exclusion constraints.
   - Orders lacked price snapshots; shifts stored weekdays as English strings and times as `"HH:mm"` strings; `maxAdvanceBookingDays` and `chairCount` were defined in settings/facilities but never enforced.

*(The "After" and "Measurable Results" sections will be completed as Phases 1–11 are delivered.)*
