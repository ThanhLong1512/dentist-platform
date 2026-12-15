# Phase 12 — Data migration from legacy MongoDB and cutover

Read `CLAUDE.md`, the Phase 2 schemas and the legacy models first. Today the legacy system appears to contain only sample data. Build the migration anyway: it is part of the portfolio story and it protects any data that does exist.

## Requirements
- `tools/migrate-legacy/`: idempotent, resumable ETL from the legacy Mongo into v2 Postgres + Mongo. Steps: extract → validate with zod → transform → load in batches → verify. Every legacy `_id` maps to a new UUID in a `legacy_id_map` table.
- Transformations to handle explicitly:
  - `"HH:mm"` strings + `Date` → `timestamptz` in Asia/Ho_Chi_Minh
  - English weekday strings → ints
  - service price → integer VND
  - orders without price snapshots → snapshot from the current price, flagged `snapshot_inferred = true`
  - `patient.gender` boolean → enum
  - `yearOfBirth` → partial date
  - bcrypt hashes kept for rehash-on-login
  - OAuth accounts created with the predictable password (audit R5) → password **removed**, identity linked
  - TOTP secrets → encrypted (or 2FA reset with an email to the user; let Long choose)
  - chat (`conservations` / `messages`) → new conversation model
  - dental records → chart + first revision.
- Validation report: row counts per entity, rejected records with reasons, checksums of key fields, sample spot-checks.
- **Dry run** against a copy of the legacy DB in a scratch stack, then the report goes to Long.
- **Cutover plan** (`docs/runbooks/cutover.md`): freeze window, final delta sync, DNS switch, legacy put read-only, then decommissioned (and secrets rotated again), rollback criteria. Users must re-login (all legacy tokens invalid) and staff must enrol in 2FA on first login.

## Done when
The dry run report is clean (or exceptions are accepted by Long), the cutover runbook is approved, and the legacy deployment shutdown is scheduled.
