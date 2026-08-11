# 📂 Appointment Booking Engine

## 🔹 Phase 3: Business Logic

**Status:** Completed

### Overview

Implemented the core PostgreSQL business logic layer for the Booking Engine. This phase moved the project from database structure into deterministic business rules covering business availability, booking validation, conflict detection, transaction creation, event logging, and request idempotency.

### Technical Changes

- **Business availability**
  - Implemented tenant-aware availability validation using tenant timezones, working hours, and availability exceptions.

- **Booking conflict detection**
  - Implemented resource-specific interval overlap detection for blocking booking statuses.

- **Booking validation**
  - Added validation for tenant ownership, client, service, and resource state before booking processing.
  - Normalized booking duration using the configured service duration.

- **Booking creation**
  - Implemented booking transaction persistence with defensive conflict checking before insertion.
  - Added generated booking ID retrieval for downstream processing.

- **Event logging**
  - Implemented booking event persistence with tenant and booking validation and flexible JSONB event payloads.

- **Idempotency handling**
  - Implemented request claiming and completion as separate functions.
  - Added duplicate request detection, request hash validation, cached response reuse, and expiration handling.

- **Database-based business logic**
  - Centralized deterministic booking decisions inside PostgreSQL functions instead of distributing core business rules across workflow nodes.

### Validation

- Business availability rules were validated against normal working hours and schedule exceptions.
- Overlapping and non-overlapping booking intervals were tested.
- Invalid or inactive business entities were rejected during booking validation.
- Validated booking requests were persisted successfully.
- Booking events were recorded independently from current booking state.
- Duplicate and reused idempotency keys were handled according to their request state.

### Current Capabilities

- Determine whether a tenant can accept a booking at a requested time.
- Detect resource booking conflicts before transaction creation.
- Validate booking entities and derive the final booking duration.
- Create persistent booking transactions.
- Record booking lifecycle events.
- Prevent repeated processing of previously handled requests.
- Provide reusable database-level business rules for future workflow orchestration.

### Next Step

- Begin Phase 4: Workflow Architecture.
- Integrate the PostgreSQL business rules into n8n workflows.
- Keep workflow nodes focused on orchestration while core booking decisions remain centralized in the database.
