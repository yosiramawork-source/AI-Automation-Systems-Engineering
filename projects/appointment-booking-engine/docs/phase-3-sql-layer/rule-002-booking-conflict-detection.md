# 📂 Appointment Booking Engine

## 🔹 Rule 002: Booking Conflict Detection

**Status:** Completed

**Type:** Business Logic

### Overview

Implemented the second PostgreSQL business rule for the Booking Engine to detect overlapping bookings for the same resource. The rule prevents conflicting booking intervals from being accepted before a booking transaction is created.

### Technical Changes

- **Resource-specific conflict detection**
  - Evaluates requested booking intervals against existing bookings for the same tenant and resource.

- **Interval overlap validation**
  - Detects conflicts using the condition that the requested start time occurs before the existing booking ends and the requested end time occurs after the existing booking starts.

- **Booking status filtering**
  - Only `pending` and `confirmed` bookings are treated as blocking reservations.
  - `cancelled`, `completed`, and `no_show` bookings do not block the resource.

- **Update and reschedule support**
  - Added optional `exclude_booking_id` handling so an existing booking can be excluded from its own conflict check during future update or reschedule operations.

- **Validation output**
  - Returns `available` to indicate whether the requested slot is free and `reason` when the slot is blocked.

### Validation

- Overlapping booking intervals returned `available = false`.
- Non-overlapping intervals returned `available = true`.
- Existing bookings with blocking statuses prevented resource conflicts.
- Non-blocking booking statuses did not prevent new bookings.
- The optional booking exclusion allows an existing booking to be ignored during conflict evaluation.

### Current Capabilities

- Detect overlapping bookings for a specific resource.
- Prevent double booking at the business-rule layer.
- Ignore non-blocking booking statuses during availability checks.
- Support conflict checks for future booking update and reschedule workflows.
- Provide a reusable conflict detection rule for workflow execution.

### Next Step

- Implement Rule 003 for the next stage of booking validation.
