# 📂 Appointment Booking Engine

## 🔹 Workflow 002: Booking Validation & Transaction Pipeline

**Status:** Completed

**Type:** Workflow Orchestration

### Overview

Implemented the primary booking workflow that transforms a normalized booking request into either a persisted booking transaction or a structured rejection. The workflow orchestrates PostgreSQL business rules through staged validation gates while keeping business decisions centralized in the database.

### Technical Changes

- **Request preparation**
  - Normalizes booking input and resolves the requested service and resource before business validation begins.

- **Booking window construction**
  - Builds the concrete `start_at` and `end_at` interval used by subsequent scheduling rules.

- **Staged business validation**
  - Executes business availability, conflict detection, and booking validation as separate PostgreSQL rule stages.

- **Validation gates**
  - Added workflow gates after each business rule to prevent invalid requests from progressing to subsequent stages.

- **Booking transaction**
  - Executes the booking creation function only after all required validation stages have passed.

- **Unified failure handling**
  - Consolidates service, resource, availability, conflict, validation, and creation failures into a normalized rejection response.

- **Error classification**
  - Separates expected business rejections from technical or data-mapping errors such as invalid UUID or timestamp input.

### Validation

- Missing services were rejected with a structured reason.
- Requests outside business operating hours were rejected.
- Existing resource booking conflicts were rejected.
- Invalid clients were rejected during booking validation.
- Valid booking requests produced a persisted booking with a generated `booking_id`.
- Repeated requests for occupied booking slots were rejected.
- Failure paths converged into a consistent rejection response.

### Current Capabilities

- Resolve booking service and resource references.
- Construct the booking time window.
- Execute layered business validation through PostgreSQL rules.
- Stop workflow progression when a validation gate fails.
- Create bookings only after required validation succeeds.
- Return normalized success and rejection responses.
- Distinguish business rejection from technical workflow errors.

### Next Step

- Extend the workflow architecture with downstream booking operations such as confirmation, cancellation, rescheduling, and notification handling.
