## 🔹 Migration 008: Create Bookings

**Status:** Completed

**Type:** Structural

### Overview

Introduced the `bookings` table as the core transaction entity of the Booking Engine. This migration connects tenants, clients, services, and resources into a single appointment record, establishing the database model for actual booking transactions.

### Technical Changes

- **Booking entity**
  - Created the `bookings` table to store appointment transactions between a customer and a tenant.

- **Entity relationships**
  - Established foreign key relationships with `tenants`, `clients`, `services`, and `resources`.

- **Schema definition**
  - Added booking attributes including `start_at`, `end_at`, `status`, `source_channel`, `notes`, `idempotency_key`, `created_at`, and `updated_at`.

- **Timestamp model**
  - Stored booking time using `TIMESTAMPTZ` to preserve timezone-aware scheduling data.

- **Transaction state**
  - Introduced booking status as a controlled lifecycle field with database-level validation.

- **Duplicate request preparation**
  - Added `idempotency_key` support to prepare the database for duplicate request protection in future workflow processing.

### Validation

- The `bookings` table was created successfully.
- Foreign key relationships to `tenants`, `clients`, `services`, and `resources` were verified.
- Invalid booking time ranges were rejected by PostgreSQL.
- Booking status values were restricted to predefined states.
- Historical booking references were preserved through restrictive foreign key behavior.

### Current Capabilities

- Record complete booking transactions in the database.
- Link each booking to a tenant, client, service, and resource.
- Store timezone-aware booking times.
- Track booking lifecycle through a controlled status field.
- Preserve booking history for future reporting and auditing.

### Next Step

- Create the `booking_sessions` table to store conversational state for in-progress booking interactions.
