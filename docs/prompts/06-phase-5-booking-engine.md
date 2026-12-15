# Phase 5 — Scheduling: availability, holds, appointments, reminders

Read `CLAUDE.md`, `docs/domain.md` and the legacy `services/slotGenerationService.js`, `slotCacheService.js`, `reservationService.js`, `appointmentService.js`, `appointmentStatusService.js`, `utils/holdSeat.js`, `providers/holdSeatExpiryListener.js`, `queues/`, `workers/` first.

## Goal
The heart of the product. It must be **correct under concurrency** and easy to reason about.

## Requirements
- **Availability**: compute free slots for (facility, service, date range, optional dentist) from shift templates − breaks − exceptions − active bookings, respecting service duration + buffer, `maxAdvanceBookingDays`, a minimum lead time, and the facility timezone. This is a pure domain function with exhaustive unit tests (DST-safe even though VN has no DST, month boundaries, breaks, overlapping exceptions). Cache per (facility, date) in Redis; invalidate on booking/schedule events.
- **Hold**: `POST /bookings/holds` creates a `hold` row inside a transaction; the DB exclusion constraint is the final arbiter. The TTL comes from settings. A user can have at most N active holds. Explicit cancel. Expiry is handled by a worker job **and** lazily in the booking transaction. No reliance on Redis keyspace notifications.
- **Confirm**: hold → appointment happens only through (a) COD/deposit-less confirmation if settings allow it, or (b) a successful payment event from Phase 6. Idempotent.
- **Appointment lifecycle**: explicit state machine (scheduled → checked_in → in_progress → completed; cancelled; no_show; rescheduled as cancel + new booking linked by `rescheduled_from_id`). Each transition has allowed roles, preconditions (e.g. cancel window from settings for patients), side effects (events), and a row in the status history.
- **Staff booking**: receptionists can book for walk-in patients, override some rules with a reason (audited).
- **Reminders**: BullMQ delayed jobs (1 day / 2 hours, configurable), rescheduled/cancelled with the appointment; channels email, SMS and later Zalo ZNS via a `NotificationChannel` port; respect user notification preferences and quiet hours.
- **Realtime**: emit domain events; the Phase 8 gateway turns them into socket events. No socket calls inside services.
- **Dashboard queries** (appointments by period, today's board per facility/dentist) as read-optimised queries; consider a materialised view.

## Tests (required)
- Property-based tests (fast-check) for slot generation.
- **Concurrency test**: 50 parallel hold requests for the same slot → exactly 1 succeeds, the rest get 409, with no orphan rows. Run it in CI against real Postgres (Testcontainers).
- State machine tests for every transition × role.
- k6 script (`infra/k6/booking.js`) for the availability + hold endpoints, with target p95 latency documented.

## Done when
Parity rows are ✅, the concurrency test passes reliably 20 runs in a row, `docs/domain.md` is updated with the final rules and a state diagram, and Long has approved.
