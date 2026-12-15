# Phase 6 — Cart, orders and payments (COD, MoMo, ZaloPay, VNPay)

Read `CLAUDE.md` §5 Payments, audit findings R2/R3/L1, and the legacy `paymentController.js`, `paymentService.js`, `orderController.js`, `config/paymentConfig.js` first. Read each provider's **current official integration docs** (signature algorithms, IPN format, query-status API, sandbox) and cite them in `docs/payments.md`.

## Goal
Money flows that are impossible to forge, safe to retry, and auditable. Scope is **sandbox only** (budget $0, no registered business). The design must be production-correct anyway, so switching to production keys is a config change only.

## Requirements
- **Cart**: server-side cart for logged-in users (merge the guest cart from localStorage on login). Prices are always re-read from the DB.
- **Order**: created from the cart or from a booking deposit. Totals are computed on the server: subtotal, discount, VAT % and deposit % from settings, rounding rules documented. Order items snapshot name + unit price. Order state machine: pending_payment → paid → fulfilled / cancelled / refunded (partial refunds supported in the model).
- **PaymentProvider port** with one adapter per provider: `createPayment(intent)`, `verifyWebhook(headers, body)`, `queryStatus(ref)`, `refund(...)` (where the provider supports it). Keys come from config per environment, never from code.
- **Payment intent**: created with an `Idempotency-Key` header from the client, a unique provider order ID, an amount locked at creation, and an expiry aligned with the booking hold TTL.
- **IPN/webhook handling** (the only trusted source of payment success):
  1. Store the raw request in Mongo `payment_webhooks_raw`.
  2. Verify the signature with a constant-time compare. Invalid → 4xx/agreed response code, audit event, alert.
  3. Load the intent by provider ref and check that amount, currency and merchant match.
  4. Apply the state transition idempotently (a duplicate IPN is a no-op that returns success to the provider).
  5. In the same PG transaction: update the intent, the order, confirm the booking (Phase 5), and write outbox events.
  6. Respond in each provider's required format.
- Return URLs (redirect back to the site) only show status by polling our API. They never change state.
- **Reconciliation job**: queries the provider status for intents stuck in `pending` after N minutes, and flags mismatches for admin.
- **COD**: creates the order in `pending_payment` with method COD. Staff mark it paid at the clinic (audited).
- Webhook endpoints: public, but rate-limited, body size limited, and optionally IP-allowlisted per provider (from config). Exempt from CSRF but protected by the signature.
- Admin: list/filter orders and payments, revenue by period (reporting module), manual refund flow with step-up auth and a reason.

## Tests
- Signature verification against provider sandbox sample payloads (fixtures from the official docs).
- A forged IPN (bad signature, altered amount, replay of an old IPN, unknown ref) is rejected and audited.
- Duplicate IPN → single state change.
- A client-supplied price or total is ignored, proven by a test.
- End-to-end in sandbox (manual checklist in `docs/payments.md`, run by Long with ngrok/cloudflared).

## Done when
R2/R3/L1 are marked fixed with test names, parity rows are ✅, and Long has approved after the sandbox run.
