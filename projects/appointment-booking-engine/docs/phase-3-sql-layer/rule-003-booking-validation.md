# 📂 Appointment Booking Engine

## 🔹 Rule 003: Booking Validation

**Status:** Completed

**Type:** Business Logic

### Overview

Implemented the master validation rule for booking requests. The rule validates tenant ownership and the state of the client, service, and resource before producing a normalized booking time range based on the configured service duration.

### Technical Changes

- **Tenant validation**
  - Verifies that the requested tenant exists before processing the booking.

- **Client validation**
  - Verifies that the client exists and belongs to the requested tenant.

- **Service validation**
  - Verifies that the requested service exists, belongs to the tenant, and is active.

- **Resource validation**
  - Verifies that the requested resource exists, belongs to the tenant, and is active.

- **Booking duration normalization**
  - Calculates `end_at` from `requested_start_at` and the configured `service.duration_minutes` instead of relying on a client-provided end time.

- **Normalized output**
  - Returns the validation result together with the normalized `start_at`, calculated `end_at`, and service duration for downstream rules.

### Validation

- Valid tenant, client, service, and resource references produced a valid normalized booking range.
- Client, service, and resource records belonging to another tenant were rejected.
- Inactive services and resources were rejected.
- Booking end time was calculated from the configured service duration.
- Invalid master data prevented downstream booking validation.

### Current Capabilities

- Validate booking master data before scheduling checks.
- Enforce tenant ownership across referenced entities.
- Reject inactive services and resources.
- Derive booking duration from service configuration.
- Produce a normalized booking time range for subsequent rules.

### Next Step

- Implement Rule 004 for the next stage of booking validation.
