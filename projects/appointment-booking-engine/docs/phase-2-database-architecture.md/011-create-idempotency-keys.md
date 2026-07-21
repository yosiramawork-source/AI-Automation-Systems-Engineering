# 📂 Appointment Booking Engine

## 🔹 Migration 011: Create Idempotency Keys

**Status:** Completed

**Type:** Reliability

### Overview

Introduced the `idempotency_keys` table to prevent duplicate request processing within the Booking Engine. This migration establishes a reliability layer that ensures repeated requests with the same idempotency key produce only one business outcome.

### Technical Changes

- **Idempotency entity**
  - Created the `idempotency_keys` table to store processed request identifiers for duplicate request detection.

- **Entity relationship**
  - Established a foreign key relationship between `idempotency_keys.tenant_id` and `tenants.id`.

- **Schema definition**
  - Added request tracking attributes including `idempotency_key`, `request_hash`, `response`, `expires_at`, and `created_at`.

- **Request outcome caching**
  - Stored cached responses using PostgreSQL `JSONB` to support safe replay of previously processed requests.

- **Uniqueness enforcement**
  - Added a composite unique constraint on (`tenant_id`, `idempotency_key`) to prevent duplicate request records within the same tenant.

### Validation

- The `idempotency_keys` table was created successfully.
- Foreign key relationships to the `tenants` table were verified.
- Duplicate idempotency keys within the same tenant were rejected by PostgreSQL.
- Cached responses could be stored in `JSONB`.
- Expiration timestamps were accepted for request lifecycle management.

### Current Capabilities

- Detect duplicate requests within a tenant.
- Return previously processed responses for repeated requests.
- Prevent duplicate workflow execution from retry events.
- Preserve tenant isolation in request tracking.

### Next Step

- Extend request tracking with processing status fields such as `processing`, `completed`, `failed`, and `expired` to improve retry recovery and workflow observability.
