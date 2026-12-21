# Domain Rules & Business Logic (Legacy Reference → v2 Specification)

This document captures the business rules observed in `BE-Dentist` and `FE-Dentist` during Phase 0. These rules serve as the functional baseline and test-case specification for the v2 rewrite.

---

## 1. Slot Generation & Availability

**Legacy sources:** `BE-Dentist/services/slotGenerationService.js`, `models/ShiftModel.js`, `utils/slotDate.js`, `utils/timeSlot.js`, `models/SettingModel.js`, `models/FacilityModel.js`.

### Current Legacy Behaviour
1. **Shift definition (`ShiftModel.js:14-53`):**
   - `DayOfWeek`: English weekday enum (`Monday` .. `Sunday`).
   - `StartTime`, `EndTime`: `"HH:mm"` strings.
   - `breaks`: array of `{ startTime, endTime }` (`"HH:mm"`).
   - `slotIntervalMinutes`: integer, default `15`, minimum `5`.
2. **Work segments (`slotGenerationService.js:24-28`, `utils/timeSlot.js:41-68`):**
   - Convert `StartTime` and `EndTime` to minutes since midnight; subtract all `breaks` intervals to produce contiguous `[seg.start, seg.end]` work segments.
3. **Service duration & buffer (`slotGenerationService.js:176-180`):**
   - `durationMinutes = service.durationMinutes ?? 30`
   - `bufferMinutes = service.bufferMinutes ?? 10` (note: `Setting.bufferMinutes` in `SettingModel.js:48-52` is defined but ignored).
   - `totalBlockMinutes = durationMinutes + bufferMinutes`.
4. **Candidate slot grid (`slotGenerationService.js:219-245`):**
   - Step `t` from `seg.start` by `slotIntervalMinutes` while `t + totalBlockMinutes <= seg.end`.
   - Candidate slot: `slotStart = t`, `slotEnd = t + durationMinutes`.
   - Overlap check uses `[t, t + durationMinutes + bufferMinutes]` against busy blocks.
5. **Busy blocks (`slotGenerationService.js:70-128`):**
   - Per `employeeId` across `getDayRange(date)`:
     - Active `Appointment` (`status` not in `["cancelled", "completed"]`)
     - Active `AppointmentReservation` (`status: "pending"`, `expiresAt > now`)
   - Each busy block is extended by `+ bufferMinutes`.
   - Overlap predicate (`utils/timeSlot.js:23-26`): `aStart < bEnd && bStart < aEnd`.
6. **Redis hold filtering (`slotGenerationService.js:208-217, 234`):**
   - Skips entire shift if `hold:appt:{shiftId}:{dateKey}` exists; skips `slotStart` if `hold:slot:{shiftId}:{dateKey}:{slotStart}` exists.

### Gaps & v2 Corrections Required
- **Timezone bug (`utils/slotDate.js:1-14`):** `normalizeSlotDate` uses local `setHours(0,0,0,0)` while `getSlotDateKey` uses UTC `toISOString().slice(0, 10)`. **v2 rule:** Store `timestamptz` in UTC; compute clinic-day boundaries and slot grids strictly in `Asia/Ho_Chi_Minh` using `date-fns-tz`.
- **`maxAdvanceBookingDays` (`SettingModel.js:53-57`, default `30`):** Defined in settings but never enforced in legacy. **v2 rule:** Enforce in both availability query and hold creation.
- **Chair capacity (`FacilityModel.js:45-49`, default `6`):** Defined on `Facility`, unused in legacy `ShiftModel`. **v2 rule:** Model `chairs` as a table per facility and enforce DB exclusion constraints on both `dentist_id` and `chair_id`.

---

## 2. Seat Hold (Reservation) & Expiry Lifecycle

**Legacy sources:** `services/reservationService.js`, `utils/holdSeat.js`, `providers/holdSeatExpiryListener.js`, `services/appointmentService.js`.

1. **Hold TTL:**
   - Legacy `utils/holdSeat.js:4-5` reads `process.env.HOLD_SEAT_TTL_SECONDS || 300` (5 minutes), ignoring `Setting.holdSeatTtlSeconds` (`SettingModel.js:43-47`, default `300`, min `60`).
   - **v2 rule:** Read TTL from `settings` table (per-facility override or global default).
2. **Hold creation (`reservationService.js:84-184`):**
   - Validates shift & patient, checks slot availability, creates `AppointmentReservation` (`status: "pending"`, `expiresAt`), acquires Redis `SET NX EX` lock (`hold:slot:{shiftId}:{dateKey}:{slotStart}`). Rolls back reservation with `409` if lock fails.
   - **v2 rule:** Enforce uniqueness and concurrency via PostgreSQL `EXCLUDE USING gist` constraint inside a transaction; do not rely on Redis locks as the source of truth.
3. **Payment checkout & extension (`reservationService.js:186-225`):**
   - Lazy-expires reservation if `expiresAt <= now`; verifies ownership; extends TTL on checkout entry.
4. **Confirmation (`reservationService.js:249-388`):**
   - Triggered by payment success or COD confirmation. Idempotent if already `"confirmed"`. Creates `Appointment`, marks reservation `"confirmed"`, schedules reminders, invalidates slot cache.
5. **Cancellation (`appointmentService.js:109-142`):**
   - Owner cancels `"pending"` reservation → `"cancelled"`, releases Redis hold.
6. **Expiry:**
   - Legacy relies on Redis keyspace notifications (`__keyevent@*__:expired`) + lazy expiry fallback.
   - **v2 rule:** Never rely on Redis keyspace notifications (unreliable on restart/eviction). Use a BullMQ delayed expiry job **and** lazy expiry inside booking transactions.

---

## 3. Appointment Lifecycle & Status Transitions

**Legacy sources:** `services/appointmentStatusService.js`, `models/AppointmentModel.js`.

- **Legacy statuses:** `scheduled`, `checked_in`, `in_progress`, `completed`, `cancelled`, `rescheduled` (default `scheduled`).
- **Legacy gap:** `updateAppointmentStatus` (`appointmentStatusService.js:42-81`) only checks `VALID_STATUSES.includes(status)` with **no transition state machine** (allows invalid transitions like `completed → scheduled`) and `rescheduleAppointment` (`appointmentStatusService.js:83-135`) omits `slotStart`/`serviceId` when checking `isSlotAvailable`.
- **v2 rule:** Enforce an explicit state machine:
  - `scheduled → checked_in | cancelled | no_show | rescheduled`
  - `checked_in → in_progress | cancelled | no_show`
  - `in_progress → completed`
  - Terminal states: `completed`, `cancelled`, `no_show`, `rescheduled` (reschedule creates a new booking linked via `rescheduled_from_id` and transitions the old one to `rescheduled`).
  - Every transition validates allowed roles, preconditions (e.g., patient cancel window from `settings`), and writes an `appointment_status_history` row.

---

## 4. Deposit, VAT & Pricing Rules

**Legacy sources:** `models/SettingModel.js:65-76`, `services/paymentService.js`, `controllers/paymentController.js`.

- `SettingModel` defines `depositPercentage` (default `20`, range `0–100`) and `vatPercentage` (default `8`, range `0–30`).
- **Legacy bug:** Neither setting is applied in `paymentService.js`; `totalPrice` is trusted directly from `req.body`.
- **v2 rule:** All prices, discounts, VAT, and deposit amounts are computed strictly on the server from DB service prices and `settings`, stored as integer VND (`bigint`/`Int`) with documented rounding rules, and snapshotted onto `order_items`.

---

## 5. Review Rating Aggregation

**Legacy sources:** `models/ReviewModel.js:33-103`.

- **Uniqueness:** One review per `(account, service)` (`{ account: 1, service: 1 }` unique index).
- **Aggregation:** Computes `ratingsQuantity` (`$sum: 1`) and `ratingsAverage` (`$avg: "$rating"`); defaults to `ratingsQuantity: 0, ratingsAverage: 4.5` when 0 reviews exist.
- **v2 rule:** Only allow reviews after the account has a `completed` appointment for that service; update materialised rating aggregates via a domain event / transaction rather than Mongoose hooks.

---

## 6. Reminders & Notifications

**Legacy sources:** `services/appointmentNotificationService.js`, `workers/notificationWorker.js`, `models/SettingModel.js:90-94`.

- **Reminder offsets (`appointmentNotificationService.js:3-4, 38-52`):**
  - `1day`: 24 hours before appointment start (`jobId: "{appointmentId}-1day"`).
  - `2hours`: 2 hours before appointment start (`jobId: "{appointmentId}-2hours"`).
  - Skip if `delay <= 0`; skip execution if appointment is `cancelled` or `completed`.
  - **Legacy bug:** `parseShiftStart` uses `shift.StartTime` instead of the booked `appointment.slotStart`, and ignores `Setting.appointmentReminderHours`.
- **Schedule-change notification:** Immediate job `"schedule-change-notify"` queued on reschedule.
- **v2 rule:** Compute reminder timestamps from the appointment's actual `starts_at` (`timestamptz`), cancel/reschedule BullMQ delayed jobs on appointment change, and respect user notification preferences & quiet hours.
