# Phase 13 — New features (after parity is shipped)

Read `CLAUDE.md` and `docs/backlog.md`. For this phase, **do not build anything yet**. Produce `docs/roadmap.md`: for each idea, the user value, effort (S/M/L), dependencies, security/privacy impact, **running cost (must be $0, or clearly marked as paid)**, **portfolio value** (what it demonstrates to an employer) and a proposed order. Long picks which ones become their own phase prompts.

Candidate features (add your own if you find better ones while reading the codebase):
1. **Zalo ZNS / Zalo OA** reminders and confirmations (the main messaging channel in Vietnam). SMS stays as fallback.
2. **Treatment plans**: multi-visit plans (e.g. braces, implants) with phases, cost estimate, installment payments and progress shown to the patient.
3. **Imaging**: X-ray / intraoral photo upload attached to teeth and sessions, viewer with zoom/compare, DICOM later.
4. **E-invoice (hoá đơn điện tử)** integration with a Vietnamese e-invoice provider, plus PDF receipts.
5. **Patient PWA**: installable, push notifications, offline view of upcoming appointments.
6. **Waitlist & smart rescheduling**: notify waitlisted patients when a slot frees up; rebook no-shows automatically.
7. **Online pre-visit forms**: medical history questionnaire before the visit, e-signature on consent forms.
8. **Passkeys (WebAuthn)** as a phishing-resistant login / 2FA for staff.
9. **Loyalty & referrals**: points, vouchers, referral codes with abuse limits.
10. **Inventory** for consumables linked to procedures; low-stock alerts.
11. **Analytics**: cohort retention, no-show rate per channel, revenue per chair-hour, dentist utilisation.
12. **Multi-tenant SaaS mode**: several independent clinics on one platform (tenant isolation through Postgres RLS). Large, so only if Long wants to productise.
13. **AI assistant (optional)**: FAQ/booking chatbot grounded on clinic content, which hands over to staff and never gives medical diagnoses. Uses the latest Claude model via the official SDK.
