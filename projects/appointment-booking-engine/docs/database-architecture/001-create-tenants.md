# 📂 Appointment Booking Engine

## 🔹 Migration 001: Create Tenants

**Status:** Completed

### Overview

Introduced the `tenants` table as the root entity of the Booking Engine domain model. This migration establishes the application's multi-tenant architecture, providing a business ownership boundary for all future domain entities.

### Technical Changes

* **Tenant entity**

  * Created the `tenants` table to represent individual businesses using the Booking Engine.

* **Primary key strategy**

  * Configured UUID as the primary key to support globally unique tenant identifiers.

* **Schema definition**

  * Added business metadata including `name`, `business_type`, `timezone`, `status`, `created_at`, and `updated_at`.

* **Database constraints**

  * Applied a `CHECK` constraint to restrict tenant status values to `active`, `inactive`, and `suspended`.

* **Development seed data**

  * Inserted an initial tenant record to support development and testing of subsequent database migrations.

### Validation

* The `tenants` table was created successfully.
* UUID primary key generation was verified.
* Status validation rejected values outside the defined constraint.
* Timestamp fields were generated automatically.
* Development tenant was inserted successfully.

### Current Capabilities

* Support multiple businesses within a shared application.
* Establish ownership boundaries for business data.
* Provide a root entity for future foreign key relationships.
* Supply a reusable tenant record for development and testing.

### Next Step

* Create the `services` table and establish its relationship with the `tenants` table through a foreign key.
