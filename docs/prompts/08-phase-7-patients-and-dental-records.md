# Phase 7 — Patients, dental records, consent and privacy

Read `CLAUDE.md` §5 Data protection, audit finding R3/R4, and the legacy `PatientModel.js`, `DentalRecordModel.js`, `patientController.js`, `dentalRecordController.js` and the FE dental-record feature first. Look up the current Vietnamese rules (Decree 13/2023/ND-CP, the Personal Data Protection Law, and the medical-records retention rules under the Law on Medical Examination and Treatment). Summarise the obligations that affect design in `docs/security/privacy.md`, label it "engineering summary, not legal advice", and link the sources.

## Goal
Treat health data as the most sensitive asset in the system.

## Requirements
- **Patients**: a patient profile may exist without an account (walk-in), and an account can be linked later through a verified flow. One account can manage dependants (e.g. a parent for a child), with explicit relationship + consent. Duplicate detection by phone blind index + name + DOB, with a merge tool for admin (audited).
- **Dental chart**: FDI notation (adult 11–48, plus primary teeth 51–85), tooth status, surfaces (M/D/O/B/L), notes. Each update creates a revision (who, when, diff), so the chart can be viewed "as of" a date. Optimistic concurrency (version number) prevents two dentists overwriting each other.
- **Medical history, treatment sessions, procedures, prescriptions**: encrypted fields, linked to appointments, services and the treating dentist.
- **Access control**: patient → own records, read-only, in a patient-friendly view. Dentist → patients they have an appointment with (past/upcoming) in their facility, or explicitly shared ones. Receptionist → demographics and appointments only, **no clinical data**. Admin → by permission. Break-glass access (emergency) requires a reason, is time-limited, is audited and triggers an alert.
- **Audit**: every read and write of clinical data emits an audit event (actor, patient, fields/section, reason when required). Admin UI and API to query the audit log per patient. A patient can see who accessed their record (feature flag).
- **Consent**: capture consent (data processing, marketing, sharing) with version + timestamp at registration and at first visit. A change of purpose requires a new consent.
- **Data subject requests**: export my data (JSON + PDF, async job, download link expires), request deletion (pseudonymise where the law requires retention), with an admin workflow and SLA timers.
- **Attachments** (preparing for X-rays/photos): private bucket, signed URLs with short expiry, virus scan hook (ClamAV container optional), metadata only in PG.

## Tests
Authorization matrix focused on clinical data (each role × each endpoint × own/other/other facility). Audit events asserted for every clinical read/write. Encryption at rest verified. Revision history and optimistic locking tested.

## Done when
R3/R4 are marked fixed, `docs/security/privacy.md` is written, parity rows are ✅, and Long has approved.
