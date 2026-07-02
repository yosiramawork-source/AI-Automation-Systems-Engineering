# 📂 Appointment Booking Engine

## 🔹 Migration 003: Create Resources

**Status:** Completed

### Overview

Introduced the `resources` table as a core scheduling entity of the Booking Engine. This migration separates service definitions from the entities responsible for fulfilling bookings, enabling the scheduling engine to support multiple business domains through a shared resource model.

### Technical Changes

* **Resource entity**

  * Created the `resources` table to represent bookable resources such as staff, rooms, equipment, or other scheduling assets.

* **Entity relationship**

  * Established a foreign key relationship between `resources.tenant_id` and `tenants.id`, ensuring resource ownership is isolated per tenant.

* **Schema definition**

  * Added resource metadata including `name`, `type`, `active`, `created_at`, and `updated_at`.

* **Generic resource model**

  * Adopted a business-agnostic resource abstraction instead of business-specific entities, allowing the booking engine to support different industries without schema changes.

* **Lifecycle management**

  * Introduced the `active` flag to disable resources while preserving historical booking references.

### Validation

* The `resources` table was created successfully.
* Foreign key constraints to the `tenants` table were verified.
* Resources were successfully associated with the development tenant.
* Resource records can be categorized independently of business type.

### Current Capabilities

* Support reusable scheduling resources across different business domains.
* Separate service definitions from execution resources.
* Maintain tenant-specific ownership of scheduling resources.
* Provide the foundation for availability checking and conflict detection.

### Next Step

* Create the `working_hours` table to define resource operating schedules and support future availability validation.
