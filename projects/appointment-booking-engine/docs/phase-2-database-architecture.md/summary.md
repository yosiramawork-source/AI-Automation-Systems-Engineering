# 📂 Appointment Booking Engine

## 🔹 Phase 2: Database Architecture

**Status:** Completed

### Overview

Defined the core database model for the Booking Engine using PostgreSQL as the source of truth. This phase established the tenant-owned domain structure, scheduling model, customer model, transaction model, audit layer, reliability layer, and initial performance indexes required before workflow implementation.

### Technical Changes

- **Multi-tenant foundation**
  - Created the `tenants` table as the root entity for all business data.

- **Service and resource model**
  - Added the `services` and `resources` tables to separate bookable services from the entities that fulfill bookings.

- **Integrity enforcement**
  - Added a composite unique constraint on `resources` to prevent duplicate resource names within the same tenant.

- **Scheduling model**
  - Added the `working_hours` table for default weekly schedules.
  - Added the `availability_exceptions` table for temporary schedule overrides and resource-specific exceptions.

- **Customer model**
  - Added the `clients` table to normalize customer data and support reusable client records.

- **Booking transaction model**
  - Added the `bookings` table as the core transaction entity linking tenants, clients, services, and resources.

- **Conversation state**
  - Added the `booking_sessions` table to persist temporary booking context during multi-turn conversations.

- **Audit layer**
  - Added the `booking_events` table to store chronological booking history and lifecycle events.

- **Reliability layer**
  - Added the `idempotency_keys` table to prevent duplicate request processing.

- **Performance optimization**
  - Added indexes for high-frequency lookup, filtering, and cleanup queries.

### Validation

- All core domain tables were created successfully.
- Foreign key relationships were established across tenant-owned entities.
- Database constraints enforced business rules such as uniqueness, valid time ranges, and status validation.
- Session state, audit history, and idempotency tracking were successfully separated from booking transactions.
- Performance indexes were created without changing the database structure.

### Current Capabilities

- Support multi-tenant booking data isolation.
- Model services, resources, customers, bookings, sessions, events, and idempotency records independently.
- Validate operating hours and schedule exceptions at the database level.
- Preserve booking history and conversation state separately from active transactions.
- Prevent duplicate requests and improve query performance for common access patterns.

### Next Step

- Begin Phase 3: SQL Layer.
- Define the booking availability queries, conflict detection logic, and transaction rules that will operate on the database schema introduced in Phase 2.
