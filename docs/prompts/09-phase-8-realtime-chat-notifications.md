# Phase 8 — Realtime gateway, chat, notifications

Read `CLAUDE.md`, audit finding R7/R10, and the legacy `providers/socketProvider.js`, `socket.js`, `MessageModel.js`, `ConservationModel.js` (sic), `messageController.js`, `conservationController.js` and FE `AdminChat.jsx` first.

## Goal
Secure realtime that scales past one process.

## Requirements
- Socket.IO gateway in `apps/api` with the **Redis adapter** (so multiple API instances work). Namespaces: `/client`, `/staff`.
- **Handshake auth** with the session cookie or the short-lived socket ticket (the Phase 3 helper). Reject unauthenticated connections. Re-check on token expiry (disconnect, then the client reconnects after refreshing).
- Rooms are **derived on the server** from the principal: `account:{id}`, `facility:{id}:staff`, `dentist:{id}`, `conversation:{id}` (joined only after a membership check). Clients can never request a room by role.
- Every inbound event: zod validation, per-socket rate limit, ack with result/error. `senderId` always comes from the principal.
- **Chat**: conversations between a customer and the clinic (a staff pool, not a single admin). Assignment to a staff member, unread counts, read receipts, typing indicator, attachments through the storage module (images/PDF, size/type limits, private signed URLs). History is paginated by cursor. Messages are persisted in Mongo **before** they are emitted. Optional profanity/PII warning for staff replies.
- **Notifications**: domain events (appointment created/changed/reminder, payment succeeded, new chat message, security alerts) → notification service → in-app inbox (Mongo) + socket push + email/SMS per user preference. Notification preferences endpoint.
- **Presence**: online staff count per facility. Never broadcast the user list to everyone (legacy `io.emit("getUsers", users)` leaks every connected user).

## Tests
Socket integration tests (socket.io-client in Vitest): an unauthenticated connection is refused; a user cannot join another conversation; a spoofed senderId is ignored; a staff member from facility A does not receive facility B events; a message is persisted before it is delivered; rate limiting works.

## Done when
R7/R10 are marked fixed, parity rows are ✅, and Long has approved.
