# 📂 Appointment Booking Engine

## 🔹 Rule 004: Booking Creation

**Status:** Completed

**Type:** Business Logic

### Overview

Implemented the booking creation rule responsible for persisting a validated booking request into the `bookings` table. The rule performs final input checks and a defensive conflict check before creating the transaction and returning its generated identifier.

### Technical Changes

- **Booking persistence**
  - Added the transaction logic required to create a new record in the `bookings` table.

- **Input validation**
  - Validates the booking time range and initial booking status before insertion.

- **Defensive conflict check**
  - Performs a final overlap check immediately before insertion to reduce the risk of concurrent requests creating conflicting bookings.

- **Transaction identifier**
  - Uses PostgreSQL `INSERT ... RETURNING` to retrieve the generated booking ID without an additional lookup query.

- **Idempotency preparation**
  - Accepts an `idempotency_key` as part of the booking creation input for integration with the separate idempotency layer.

### Validation

- Valid booking requests created a persistent booking record.
- Generated booking identifiers were returned after successful insertion.
- Invalid time ranges were rejected before persistence.
- Invalid booking statuses were rejected.
- Conflicting booking intervals were rejected by the final conflict check.

### Current Capabilities

- Persist validated booking requests as transactions.
- Return the generated booking identifier for downstream processing.
- Perform defensive conflict validation immediately before insertion.
- Accept idempotency information for future request-reliability handling.

### Next Step

- Implement Rule 005 for the next stage of the Booking Engine business logic.
