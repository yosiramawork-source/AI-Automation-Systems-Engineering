📂 Appointment Booking Engine

🔹 Migration 006: Create Availability Exceptions

Status: Completed

Type: Structural

Overview

Introduced the "availability_exceptions" table to support temporary overrides of tenant operating schedules. This migration extends the scheduling model by separating recurring weekly schedules from date-specific exceptions, providing a flexible foundation for booking validation.

Technical Changes

- Availability exceptions entity
  
  - Created the "availability_exceptions" table to store temporary schedule overrides for tenants and individual resources.

- Entity relationships
  
  - Established foreign key relationships with "tenants" and an optional relationship with "resources", allowing exceptions to apply either business-wide or to a specific resource.

- Schema definition
  
  - Added scheduling attributes including "exception_date", "is_closed", "open_time", "close_time", "reason", "created_at", and "updated_at".

- Business validation
  
  - Applied "CHECK" constraints to ensure schedule consistency. Closed days may omit operating hours, while open days require valid opening and closing times with "open_time" preceding "close_time".

- Scheduling model
  
  - Extended the scheduling architecture by introducing a dedicated layer for temporary schedule overrides without modifying the default weekly schedule.

Validation

- The "availability_exceptions" table was created successfully.
- Foreign key relationships to "tenants" and "resources" were verified.
- Invalid exception schedules were rejected by PostgreSQL through "CHECK" constraints.
- Business-wide and resource-specific exceptions were both supported.

Current Capabilities

- Define temporary operating schedule overrides.
- Support business-wide and resource-specific availability changes.
- Preserve default weekly schedules while applying date-specific exceptions.
- Provide the scheduling foundation required for booking validation workflows.

Next Step

- Create the "clients" table to introduce customer records and establish the relationship between customers and future booking transactions.
