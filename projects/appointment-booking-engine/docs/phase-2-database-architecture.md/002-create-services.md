# 📂 Appointment Booking Engine

## 🔹 Migration 002: Create Services

**Status:** Completed

### Overview

Introduced the `services` table as the first tenant-owned business entity in the Booking Engine domain model. This migration establishes the service catalog that defines what customers can book and separates service configuration from booking transactions.

### Technical Changes

* **Service entity**

  * Created the `services` table to store reusable services offered by each tenant.

* **Entity relationship**

  * Established a foreign key relationship between `services.tenant_id` and `tenants.id`, ensuring every service belongs to a single tenant.

* **Schema definition**

  * Added service metadata including `name`, `duration_minutes`, `price`, `active`, `created_at`, and `updated_at`.

* **Data validation**

  * Added database validation to ensure service duration is greater than zero.

* **Lifecycle management**

  * Introduced the `active` flag to allow services to be disabled without removing historical records.

### Validation

* The `services` table was created successfully.
* Foreign key constraints to the `tenants` table were verified.
* Duration validation prevented invalid service values.
* Service records were successfully associated with the development tenant.

### Current Capabilities

* Maintain a tenant-specific catalog of bookable services.
* Reuse service definitions across multiple bookings.
* Configure service duration and pricing independently from booking records.
* Preserve inactive services for historical consistency.

### Next Step

* Create the `resources` table to represent bookable staff, rooms, or other scheduling resources and establish its relationship with tenants.
