📂 Appointment Booking Engine

🔹 Migration 005: Create Working Hours

Status: Completed

Type: Structural

Overview

Introduced the "working_hours" table to define the default operating schedule for each tenant. This migration establishes the first layer of booking validation by providing a normalized model for business operating hours before resource availability is evaluated.

Technical Changes

- Working hours entity
  
  - Created the "working_hours" table to store weekly operating schedules for each tenant.

- Entity relationship
  
  - Established a foreign key relationship between "working_hours.tenant_id" and "tenants.id".

- Schema definition
  
  - Added schedule attributes including "day_of_week", "open_time", "close_time", "active", "created_at", and "updated_at".

- Business validation
  
  - Applied "CHECK" constraints to ensure valid weekday values ("0–6") and to require "open_time" to be earlier than "close_time".

- Schedule integrity
  
  - Added the "uq_working_day" composite unique constraint to prevent duplicate schedules for the same tenant and day of the week.

Validation

- The "working_hours" table was created successfully.
- Foreign key relationships to the "tenants" table were verified.
- Invalid weekday values and invalid time ranges were rejected by PostgreSQL.
- Duplicate schedules for the same tenant and weekday were prevented by the unique constraint.

Current Capabilities

- Define tenant-specific weekly operating schedules.
- Validate business operating hours at the database level.
- Prevent duplicate daily schedules within a tenant.
- Provide the scheduling foundation for future booking validation.

Next Step

- Create the "availability_exceptions" table to support temporary schedule overrides such as holidays, special operating hours, and business closures.
