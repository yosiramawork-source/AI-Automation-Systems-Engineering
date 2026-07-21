# 📂 Appointment Booking Engine

## 🔹 Migration 010: Create Booking Events

**Status:** Completed

**Type:** Structural

### Overview

Introduced the `booking_events` table to store the chronological history of booking-related actions. This migration adds an audit layer that separates current booking state from historical lifecycle events, improving traceability and future reporting support.

### Technical Changes

- **Event audit entity**
  - Created the `booking_events` table to record significant events throughout the booking lifecycle.

- **Entity relationship**
  - Established a foreign key relationship between `booking_events.booking_id` and `bookings.id`.

- **Schema definition**
  - Added event attributes including `event_type`, `actor`, `payload`, and `created_at`.

- **Event payload storage**
  - Used PostgreSQL `JSONB` for event payloads to support flexible event-specific metadata without schema changes.

- **Audit timeline**
  - Designed booking events as chronological, append-only records for lifecycle traceability.

### Validation

- The `booking_events` table was created successfully.
- Foreign key relationships to the `bookings` table were verified.
- Event payloads could be stored in `JSONB`.
- Event timestamps were generated automatically.
- Booking-related lifecycle actions can now be recorded independently from the booking record itself.

### Current Capabilities

- Preserve a chronological history of booking actions.
- Separate current booking state from audit history.
- Record system, AI, admin, and customer-related booking events.
- Support future debugging, reporting, and analytics use cases.

### Next Step

- Create the `idempotency_keys` table to prevent duplicate booking requests during workflow execution.
