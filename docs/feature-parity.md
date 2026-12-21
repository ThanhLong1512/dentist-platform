# Feature Parity Checklist (Legacy v1 → v2)

This checklist tracks 100% functional parity between `BE-Dentist` / `FE-Dentist` and the v2 platform (`/api/v2/*`, `apps/web`, `apps/admin`, `apps/worker`).

Legend: `☐` Pending · `✅` Done · `DROP` Intentionally removed (with reason)

---

## 1. Backend API Endpoints (Legacy `/api/v1/*` → v2 `/api/v2/*`)

### Health & Docs
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/health` | Public | - | Service health check | `health` | `GET /health/live`, `GET /health/ready` | ☐ |
| GET | `/api-docs` | Public | - | Swagger UI | `openapi` | `GET /api/docs` (non-prod / admin only) | ☐ |

### Users / Auth (`/api/v1/users`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| POST | `/api/v1/users/login` | Public | - | Email/password login | `identity` | `POST /api/v2/auth/login` | ☐ |
| DELETE | `/api/v1/users/logout` | `isAuthorized` | Any | Logout current session | `identity` | `POST /api/v2/auth/logout` | ☐ |
| PUT | `/api/v1/users/refreshToken` | `isAuthorized` | Any | Refresh access token | `identity` | `POST /api/v2/auth/refresh` | ☐ |
| POST | `/api/v1/users/register` | Public | - | Register patient account | `identity` | `POST /api/v2/auth/register` | ☐ |
| GET | `/api/v1/users/get_2fa_qr_code` | `isAuthorized` | Any | Generate TOTP QR code | `identity` | `POST /api/v2/auth/2fa/enroll/start` | ☐ |
| POST | `/api/v1/users/setUp2FA` | `isAuthorized` | Any | Confirm & enable 2FA | `identity` | `POST /api/v2/auth/2fa/enroll/confirm` | ☐ |
| PUT | `/api/v1/users/verify2FA` | `isAuthorized` | Any | Verify 2FA login challenge | `identity` | `POST /api/v2/auth/2fa/verify` | ☐ |
| POST | `/api/v1/users/loginGoogle` | Public | - | Google OAuth login | `identity` | `POST /api/v2/auth/oauth/google` | ☐ |
| POST | `/api/v1/users/loginFacebook` | Public | - | Facebook OAuth login | `identity` | `POST /api/v2/auth/oauth/facebook` | ☐ |
| POST | `/api/v1/users/send_recovery_email` | Public | - | Request password reset email | `identity` | `POST /api/v2/auth/forgot-password` | ☐ |
| POST | `/api/v1/users/reset_password` | Public | - | Reset password | `identity` | `POST /api/v2/auth/reset-password` | ☐ |

### Accounts (`/api/v1/accounts`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/accounts/` | `isAuthorized` | Any (bug) | List accounts (admin) | `identity`/`access` | `GET /api/v2/admin/accounts` | ☐ |
| GET | `/api/v1/accounts/me` | `isAuthorized` | Any | Current user profile & permissions | `identity` | `GET /api/v2/me` | ☐ |
| PATCH | `/api/v1/accounts/updateMe` | `isAuthorized` | Any | Update own profile/avatar | `identity` | `PATCH /api/v2/me` | ☐ |
| GET | `/api/v1/accounts/:id` | `isAuthorized` | Any (bug) | Get account by ID | `identity`/`access` | `GET /api/v2/admin/accounts/:id` | ☐ |
| PATCH | `/api/v1/accounts/:id` | `isAuthorized` | `admin, user` (bug) | Update/lock account (admin) | `identity`/`access` | `PATCH /api/v2/admin/accounts/:id` | ☐ |

### Employees (`/api/v1/employees`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/employees/` | Public | - | List clinic staff/dentists | `staff` | `GET /api/v2/employees` | ☐ |
| GET | `/api/v1/employees/:id` | Public | - | Get dentist detail | `staff` | `GET /api/v2/employees/:id` | ☐ |
| POST | `/api/v1/employees/` | `isAuthorized` | `admin` | Create employee | `staff` | `POST /api/v2/admin/employees` | ☐ |
| POST | `/api/v1/employees/:id` | `isAuthorized` | `admin` | Duplicate employee | `staff` | `POST /api/v2/admin/employees/:id/duplicate` | ☐ |
| PATCH | `/api/v1/employees/:id` | `isAuthorized` | `admin` | Update employee | `staff` | `PATCH /api/v2/admin/employees/:id` | ☐ |
| DELETE | `/api/v1/employees/:id` | `isAuthorized` | `admin` | Delete employee | `staff` | `DELETE /api/v2/admin/employees/:id` | ☐ |

### Patients (`/api/v1/patients`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/patients/` | `isAuthorized` | `admin, user` (bug) | List patients | `patients` | `GET /api/v2/patients` | ☐ |
| POST | `/api/v1/patients/` | `isAuthorized` | `admin, user` | Create patient profile | `patients` | `POST /api/v2/patients` | ☐ |
| POST | `/api/v1/patients/duplicate/:id` | `isAuthorized` | `admin, user` | Duplicate patient | `patients` | — | DROP (replace with proper walk-in/dependant model) |
| GET | `/api/v1/patients/:id` | `isAuthorized` | `admin, user` (bug) | Get patient detail | `patients` | `GET /api/v2/patients/:id` | ☐ |
| PATCH | `/api/v1/patients/:id` | `isAuthorized` | `admin, user` (bug) | Update patient | `patients` | `PATCH /api/v2/patients/:id` | ☐ |
| DELETE | `/api/v1/patients/:id` | `isAuthorized` | `admin, user` (bug) | Delete/pseudonymise patient | `patients` | `DELETE /api/v2/patients/:id` | ☐ |

### Services (`/api/v1/services`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/services/` | Public | - | List dental services | `catalog` | `GET /api/v2/services` | ☐ |
| GET | `/api/v1/services/:id` | Public | - | Get service detail | `catalog` | `GET /api/v2/services/:id` | ☐ |
| POST | `/api/v1/services/` | `isAuthorized` | `admin` | Create service | `catalog` | `POST /api/v2/admin/services` | ☐ |
| POST | `/api/v1/services/duplicate/:id` | `isAuthorized` | `admin` | Duplicate service | `catalog` | `POST /api/v2/admin/services/:id/duplicate` | ☐ |
| PATCH | `/api/v1/services/:id` | `isAuthorized` | `admin` | Update service | `catalog` | `PATCH /api/v2/admin/services/:id` | ☐ |
| DELETE | `/api/v1/services/:id` | `isAuthorized` | `admin` | Delete/deactivate service | `catalog` | `DELETE /api/v2/admin/services/:id` | ☐ |

### Appointments & Availability (`/api/v1/appointments`, `/api/v1/availability`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/availability/slots` | Public | - | Query free booking slots | `scheduling` | `GET /api/v2/availability/slots` | ☐ |
| GET | `/api/v1/appointments/getMyAppointment` | `isAuthorized` | `admin, user` | Patient's own appointments | `scheduling` | `GET /api/v2/me/appointments` | ☐ |
| GET | `/api/v1/appointments/getByPeriod/:period` | `isAuthorized` | `admin` | Appointment stats by period | `reporting` | `GET /api/v2/admin/reports/appointments` | ☐ |
| POST | `/api/v1/appointments/hold` | `isAuthorized` | `user` | Hold a slot temporarily | `scheduling` | `POST /api/v2/bookings/holds` | ☐ |
| DELETE | `/api/v1/appointments/reservations/:reservationId/cancel` | `isAuthorized` | `user` | Cancel pending hold | `scheduling` | `DELETE /api/v2/bookings/holds/:id` | ☐ |
| GET | `/api/v1/appointments/` | `isAuthorized` | `admin, user` | List appointments (staff) | `scheduling` | `GET /api/v2/admin/appointments` | ☐ |
| POST | `/api/v1/appointments/` | `isAuthorized` | `admin, user` | Create appointment (staff walk-in) | `scheduling` | `POST /api/v2/admin/appointments` | ☐ |
| PATCH | `/api/v1/appointments/:id/status` | `isAuthorized` | `admin` | Transition appointment status | `scheduling` | `PATCH /api/v2/appointments/:id/status` | ☐ |
| PATCH | `/api/v1/appointments/:id/reschedule` | `isAuthorized` | `admin` | Reschedule appointment | `scheduling` | `POST /api/v2/appointments/:id/reschedule` | ☐ |
| GET | `/api/v1/appointments/:id` | `isAuthorized` | `admin, user` | Get appointment detail | `scheduling` | `GET /api/v2/appointments/:id` | ☐ |
| PATCH | `/api/v1/appointments/:id` | `isAuthorized` | `user, admin` | Update appointment | `scheduling` | `PATCH /api/v2/admin/appointments/:id` | ☐ |
| DELETE | `/api/v1/appointments/:id` | `isAuthorized` | `user, admin` | Cancel/delete appointment | `scheduling` | `POST /api/v2/appointments/:id/cancel` | ☐ |

### Shifts (`/api/v1/shifts`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/shifts/` | Public | - | List shifts | `staff` | `GET /api/v2/shifts` | ☐ |
| GET | `/api/v1/shifts/:dayOfWeek` | Public | - | Shifts by weekday | `staff` | `GET /api/v2/shifts?weekday=...` | ☐ |
| POST | `/api/v1/shifts/` | `isAuthorized` | `admin` | Create shift template | `staff` | `POST /api/v2/admin/shifts` | ☐ |
| POST | `/api/v1/shifts/batch` | `isAuthorized` | `admin` | Batch create shifts | `staff` | `POST /api/v2/admin/shifts/batch` | ☐ |
| PATCH | `/api/v1/shifts/:id` | `isAuthorized` | `admin` | Update shift | `staff` | `PATCH /api/v2/admin/shifts/:id` | ☐ |
| DELETE | `/api/v1/shifts/:id` | `isAuthorized` | `admin` | Delete shift | `staff` | `DELETE /api/v2/admin/shifts/:id` | ☐ |

### Payments (`/api/v1/payments`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| POST | `/api/v1/payments/paymentWithCOD` | `isAuthorized` | Any | Create COD payment | `payments` | `POST /api/v2/payments/intents` | ☐ |
| POST | `/api/v1/payments/paymentWithMoMo` | `isAuthorized` | Any | Create MoMo payment | `payments` | `POST /api/v2/payments/intents` | ☐ |
| POST | `/api/v1/payments/paymentWithZaloPay` | `isAuthorized` | Any | Create ZaloPay payment | `payments` | `POST /api/v2/payments/intents` | ☐ |
| POST | `/api/v1/payments/paymentWithVnPay` | `isAuthorized` | Any | Create VNPay payment | `payments` | `POST /api/v2/payments/intents` | ☐ |
| POST | `/api/v1/payments/callbackwithZaloPay` | Public | - | ZaloPay IPN webhook | `payments` | `POST /api/v2/payments/webhooks/zalopay` | ☐ |
| POST | `/api/v1/payments/callbackwithMoMo` | Public | - | MoMo IPN webhook | `payments` | `POST /api/v2/payments/webhooks/momo` | ☐ |
| POST | `/api/v1/payments/callbackwithVNPay` | Public | - | VNPay IPN webhook | `payments` | `POST /api/v2/payments/webhooks/vnpay` | ☐ |

### Search (`/api/v1/search`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/search/patients` | Public (bug) | - | Search patients | `search` | `GET /api/v2/admin/search/patients` | ☐ |
| GET | `/api/v1/search/services` | Public | - | Search services | `search` | `GET /api/v2/search/services` | ☐ |
| GET | `/api/v1/search/appointments` | Public (bug) | - | Search appointments | `search` | `GET /api/v2/admin/search/appointments` | ☐ |

### Orders (`/api/v1/orders`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/orders/getOrderByUser` | `isAuthorized` | `admin, user` | Patient's own orders | `commerce` | `GET /api/v2/me/orders` | ☐ |
| GET | `/api/v1/orders/getRevenueByPeriod/:period` | `isAuthorized` | `admin` | Revenue stats by period | `reporting` | `GET /api/v2/admin/reports/revenue` | ☐ |
| GET | `/api/v1/orders/` | `isAuthorized` | `admin, user` (bug) | List all orders (staff) | `commerce` | `GET /api/v2/admin/orders` | ☐ |
| GET | `/api/v1/orders/:id` | `isAuthorized` | `admin, user` (bug) | Get order detail | `commerce` | `GET /api/v2/orders/:id` | ☐ |
| POST | `/api/v1/orders/` | `isAuthorized` | `admin, user` (bug) | Create order | `commerce` | `POST /api/v2/orders` | ☐ |
| PATCH | `/api/v1/orders/:id` | `isAuthorized` | `admin, user` (bug) | Update order | `commerce` | `PATCH /api/v2/admin/orders/:id` | ☐ |
| DELETE | `/api/v1/orders/:id` | `isAuthorized` | `admin, user` (bug) | Delete/cancel order | `commerce` | `POST /api/v2/orders/:id/cancel` | ☐ |

### Reviews (`/api/v1/reviews`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/reviews/` | Public | - | List reviews | `catalog` | `GET /api/v2/reviews` | ☐ |
| GET | `/api/v1/reviews/:id` | Public | - | Get review detail | `catalog` | `GET /api/v2/reviews/:id` | ☐ |
| GET | `/api/v1/reviews/getReviewStatsByPeriod/:period` | `isAuthorized` | `admin` | Review stats by period | `reporting` | `GET /api/v2/admin/reports/reviews` | ☐ |
| POST | `/api/v1/reviews/` | `isAuthorized` | `user, admin` | Create review | `catalog` | `POST /api/v2/services/:id/reviews` | ☐ |
| PATCH | `/api/v1/reviews/:id` | `isAuthorized` | `user, admin` | Update own review | `catalog` | `PATCH /api/v2/reviews/:id` | ☐ |
| DELETE | `/api/v1/reviews/:id` | `isAuthorized` | `user, admin` | Delete review | `catalog` | `DELETE /api/v2/reviews/:id` | ☐ |

### Chat: Conversations & Messages (`/api/v1/conservations`, `/api/v1/messages`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/conservations/` | `isAuthorized` | Any (bug) | List conversations | `messaging` | `GET /api/v2/conversations` | ☐ |
| POST | `/api/v1/conservations/` | `isAuthorized` | Any | Create conversation | `messaging` | `POST /api/v2/conversations` | ☐ |
| GET | `/api/v1/conservations/getConservationByMembers` | `isAuthorized` | Any | Find conversation by members | `messaging` | `GET /api/v2/conversations` | ☐ |
| POST | `/api/v1/messages/upload` | `isAuthorized` | Any | Upload chat attachment | `messaging`/`storage` | `POST /api/v2/conversations/:id/attachments` | ☐ |
| GET | `/api/v1/messages/` | `isAuthorized` | Any (bug) | List all messages | `messaging` | — | DROP (security risk; use per-conversation endpoint) |
| POST | `/api/v1/messages/` | `isAuthorized` | Any | Send message | `messaging` | `POST /api/v2/conversations/:id/messages` | ☐ |
| GET | `/api/v1/messages/:conservationID` | `isAuthorized` | Any (bug) | Get conversation messages | `messaging` | `GET /api/v2/conversations/:id/messages` | ☐ |

### Dental Records (`/api/v1/dental-records`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/dental-records/patient/:patientId` | `isAuthorized` | `admin, user` (bug) | Get patient dental record | `patients` | `GET /api/v2/patients/:id/dental-record` | ☐ |
| PATCH | `/api/v1/dental-records/patient/:patientId/medical-history` | `isAuthorized` | `admin, user` (bug) | Update medical history | `patients` | `PATCH /api/v2/patients/:id/medical-history` | ☐ |
| PATCH | `/api/v1/dental-records/patient/:patientId/tooth` | `isAuthorized` | `admin, user` (bug) | Update single tooth | `patients` | `PATCH /api/v2/patients/:id/dental-chart` | ☐ |
| PATCH | `/api/v1/dental-records/patient/:patientId/teeth/batch` | `isAuthorized` | `admin, user` (bug) | Batch update teeth | `patients` | `PATCH /api/v2/patients/:id/dental-chart` | ☐ |
| POST | `/api/v1/dental-records/patient/:patientId/sessions` | `isAuthorized` | `admin, user` (bug) | Add treatment session | `patients` | `POST /api/v2/patients/:id/sessions` | ☐ |
| DELETE | `/api/v1/dental-records/patient/:patientId/sessions/:sessionId` | `isAuthorized` | `admin, user` (bug) | Delete treatment session | `patients` | `DELETE /api/v2/patients/:id/sessions/:sessionId` | ☐ |

### Facilities & Settings (`/api/v1/facilities`, `/api/v1/settings`)
| Method | Legacy Path | Auth Today | Role Today | Purpose | Target v2 Module | Target v2 Endpoint | Status |
|---|---|---|---|---|---|---|---|
| GET | `/api/v1/facilities/` | Public | - | List clinic facilities | `clinic` | `GET /api/v2/facilities` | ☐ |
| GET | `/api/v1/facilities/:id` | Public | - | Get facility detail | `clinic` | `GET /api/v2/facilities/:id` | ☐ |
| POST | `/api/v1/facilities/` | `isAuthorized` | `admin` | Create facility | `clinic` | `POST /api/v2/admin/facilities` | ☐ |
| PATCH | `/api/v1/facilities/:id` | `isAuthorized` | `admin` | Update facility | `clinic` | `PATCH /api/v2/admin/facilities/:id` | ☐ |
| DELETE | `/api/v1/facilities/:id` | `isAuthorized` | `admin` | Delete facility | `clinic` | `DELETE /api/v2/admin/facilities/:id` | ☐ |
| GET | `/api/v1/settings/` | Public | - | Get clinic settings | `clinic` | `GET /api/v2/settings` (public subset) / `GET /api/v2/admin/settings` | ☐ |
| PATCH | `/api/v1/settings/` | `isAuthorized` | `admin` | Update settings | `clinic` | `PATCH /api/v2/admin/settings` | ☐ |
| POST | `/api/v1/settings/reset` | `isAuthorized` | `admin` | Reset settings to default | `clinic` | `POST /api/v2/admin/settings/reset` | ☐ |

---

## 2. Frontend Screens & Routes (`FE-Dentist/src/App.jsx`)

### Customer Site (`apps/web`, Next.js)
| Legacy Route | Component | APIs Called | Status |
|---|---|---|---|
| `/home` | `Home.jsx` | `getServices`, `getEmployees` | ☐ |
| `/booking` | `Booking.jsx` | `getServices`, `getEmployees`, `getAvailableSlots`, `holdAppointment` | ☐ |
| `/contact` | `Contact.jsx` | `getServices`, `getAvailableSlots`, `holdAppointment` | ☐ |
| `/facilities` | `Facilities.jsx` (`FacilityMap.jsx`) | `getFacilities` (replace Google Maps with Leaflet + OSM) | ☐ |
| `/shop` | `Shop.jsx` | `getServices`, `searchServices` | ☐ |
| `/shop/:ServiceID` | `DetailService.jsx` | `getServices`, `postReview`, `updateReview`, `deleteReview` | ☐ |
| `/blog` | `Blog.jsx` | CMS `blog_posts` (Mongo) | ☐ |
| `/cart` | `Cart.jsx` | Server-side cart + guest localStorage merge | ☐ |
| `/checkout` | `Checkout.jsx` | `payWith{COD,MoMo,ZaloPay,VNPay}` | ☐ |
| `/appointment/checkout` | `AppointmentCheckout.jsx` | `cancelReservation`, `payWith*` | ☐ |
| `/login`, `/register` | `Login.jsx` | `login`, `register`, `loginGoogle`, `loginFacebook`, 2FA verify/setup | ☐ |
| `/forgot-password`, `/reset-password` | `ForgotPassword.jsx`, `ResetPassword.jsx` | `forgot-password`, `reset-password` (server token) | ☐ |
| `/account/profile` | `AccountLayout.jsx`, `Account.jsx` | `me`, `updateMe`, `logout`, sessions/2FA/export/delete | ☐ |
| `/account/appointments` | `Appointment.jsx` | `getMyAppointment`, Socket.IO updates | ☐ |
| `/account/orders` | `Order.jsx` | `getOrderByUser` | ☐ |
| Global Chat Widget | `Chat.jsx` | `conversations`, `messages`, `upload`, Socket.IO | ☐ |

### Admin Back-Office (`apps/admin`, Vite + React + TS)
| Legacy Route | Component | APIs Called | Status |
|---|---|---|---|
| `/admin/dashboard` | `Dashboard.jsx` | `getRevenueByPeriod`, `getAppointmentByPeriod`, `getReviewStatsByPeriod` | ☐ |
| `/admin/patients` | `Patient.jsx` | `patients/*`, `searchPatients`, `dental-records/*` | ☐ |
| `/admin/services` | `Service.jsx` | `services/*` | ☐ |
| `/admin/shifts` | `Shift.jsx` | `shifts/*` | ☐ |
| `/admin/appointments` | `admin/Booking.jsx` | `appointments/*`, `searchAppointments`, `updateStatus`, `reschedule` | ☐ |
| `/admin/orders` | `Orders.jsx` | `orders/*` | ☐ |
| `/admin/users` | `User.jsx` | `accounts/*` | ☐ |
| `/admin/facilities` | `admin/Facility.jsx` | `facilities/*` | ☐ |
| `/admin/employees` | `Employee.jsx` | `employees/*` | ☐ |
| `/admin/settings` | `Setting.jsx` | `settings/*` | ☐ |
| Admin Chat Inbox | `AdminChat.jsx` | `conversations/*`, `messages/*`, Socket.IO | ☐ |

---

## 3. Background Jobs, Socket Events & Dead Code

| Kind | Legacy Name / Location | Purpose | Target v2 | Status |
|---|---|---|---|---|
| BullMQ Job | `appointment-reminder` (`workers/notificationWorker.js`) | Send 1-day & 2-hour reminders | `apps/worker` (`notifications`) | ☐ |
| BullMQ Job | `schedule-change-notify` (`workers/notificationWorker.js`) | Notify patient on reschedule | `apps/worker` (`notifications`) | ☐ |
| Redis Keyspace | `holdSeatExpiryListener.js` | Mark expired pending holds | `apps/worker` BullMQ delayed job + lazy PG expiry | ☐ |
| Socket Event (C→S) | `addUser`, `joinDashboard`, `sendMessage` | Join rooms, send chat | Authenticated `/client` & `/staff` namespaces | ☐ |
| Socket Event (S→C) | `getMessage`, `admin:chat:incoming`, `appointment:updated`, `notification:push` | Realtime chat & booking updates | Server-derived rooms, Zod-validated payloads | ☐ |
| Socket Event (S→C) | `getUsers` (`socketProvider.js:50,97`) | Broadcasts all connected users | **DROP** (privacy leak; replace with online staff count per facility) | DROP |
| Dead File | `BE-Dentist/socket.js:1-94` | Unused standalone Socket.IO server | **DROP** (superseded by `providers/socketProvider.js`) | DROP |
