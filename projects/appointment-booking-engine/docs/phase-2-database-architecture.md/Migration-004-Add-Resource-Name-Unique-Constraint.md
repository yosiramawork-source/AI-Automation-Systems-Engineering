📂 Appointment Booking Engine

🔹 Migration 004: Add Resource Name Unique Constraint

Status: Completed

Type: Integrity

Overview

Strengthened data integrity by introducing a composite unique constraint on the "resources" table. This migration enforces resource name uniqueness within each tenant while preserving independent resource catalogs across different businesses.

Technical Changes

- Business integrity constraint
  
  - Added the "uq_resources_tenant_name" composite unique constraint on ("tenant_id", "name").

- Multi-tenant uniqueness
  
  - Enforced unique resource names within a tenant while allowing different tenants to use identical resource names.

- Schema refinement
  
  - Improved data integrity without modifying the existing table structure or relationships.

Validation

- Duplicate resource names within the same tenant were rejected by PostgreSQL.
- Identical resource names across different tenants remained valid.
- Existing foreign key relationships were unaffected by the new constraint.

Current Capabilities

- Prevent duplicate resource definitions within a tenant.
- Preserve tenant isolation for resource management.
- Enforce business integrity directly at the database level.

Next Step

- Create the "working_hours" table to define operating schedules for booking resources.
