# 📂 Appointment Booking Engine

## 🔹 Rule 001: Business Availability Check

**Status:** Completed

**Type:** Business Logic

### Overview

Implemented the first PostgreSQL business rule for the Booking Engine to determine whether a tenant can accept a booking within the requested time range. The rule acts as the initial booking guard and evaluates tenant-specific timezone, availability exceptions, and default working hours before subsequent booking validation.

### Technical Changes

- **Tenant-aware time validation**
  - Retrieves the tenant timezone and converts the requested `TIMESTAMPTZ` range into the tenant's local date and time.

- **Availability exception priority**
  - Checks business-wide `availability_exceptions` before falling back to the tenant's default `working_hours`.

- **Exception handling**
  - Rejects bookings when the business is closed for the requested date.
  - Applies limited operating hours when an exception defines a temporary schedule.

- **Default schedule validation**
  - Uses the tenant's active weekly schedule when no availability exception exists.

- **Validation output**
  - Returns `available` as the business availability decision and `reason` when the request is rejected.

### Validation

- Requests within normal working hours returned `available = true`.
- Requests outside normal operating hours were rejected.
- Business-wide availability exceptions took priority over `working_hours`.
- Closed-date exceptions rejected booking requests.
- Limited-hour exceptions were applied instead of the default schedule.
- Tenant timezone was used when evaluating the requested booking time.

### Current Capabilities

- Determine whether a business is operating at a requested booking time.
- Support tenant-specific timezones.
- Apply temporary business-wide schedule overrides.
- Fall back to the default weekly operating schedule.
- Return a deterministic availability decision before subsequent booking rules execute.

### Next Step

- Implement Rule 002 for the next stage of booking validation.
