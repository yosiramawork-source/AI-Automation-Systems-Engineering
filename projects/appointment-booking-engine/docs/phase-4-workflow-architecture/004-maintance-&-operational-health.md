# 📂 Appointment Booking Engine

## 🔹 Workflow 004: Maintenance & Operational Health

**Status:** Completed

**Type:** Workflow Orchestration

### Overview

Implemented a scheduled maintenance workflow to manage temporary system state and detect abnormal idempotency conditions. The workflow runs every 15 minutes and handles booking session expiration, expired idempotency cleanup, stuck request detection, and operational health reporting.

### Technical Changes

- **Session maintenance**
  - Automatically transitions expired active booking sessions from `active` to `expired`.

- **Idempotency cleanup**
  - Removes idempotency records whose `expires_at` has passed.

- **Stuck request detection**
  - Detects idempotency requests with `response IS NULL` that have remained unresolved for more than 30 minutes.

- **Operational reporting**
  - Aggregates maintenance metrics into a single health report containing `sessions_expired`, `idempotency_keys_deleted`, and `stuck_requests`.

- **Database-generated metrics**
  - Uses PostgreSQL CTEs with `RETURNING` and `COUNT(*)` to produce explicit processing metrics for n8n.

- **Non-destructive anomaly detection**
  - Stuck requests are reported as warnings without automatic deletion, retry, or state mutation.

### Validation

- Expired booking sessions were successfully transitioned to `expired`.
- Expired idempotency keys were successfully removed.
- Stuck idempotency requests were detected and reported as `warning`.
- Maintenance metrics were returned explicitly by PostgreSQL.
- Repeated workflow executions did not reprocess already-maintained records.

### Current Capabilities

- Automatically maintain expired booking sessions.
- Clean up expired idempotency records.
- Detect potentially stuck idempotency requests.
- Generate periodic operational health metrics.
- Separate maintenance and anomaly detection from booking business logic.

### Next Step

- Continue Phase 4 integration and hardening across workflow execution, session lifecycle, idempotency handling, and external channel delivery.
