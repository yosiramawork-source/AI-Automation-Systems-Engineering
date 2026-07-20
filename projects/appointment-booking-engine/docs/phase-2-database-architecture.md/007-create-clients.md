📂 Appointment Booking Engine

🔹 Migration 007: Create Clients

Status: Completed

Type: Structural

Overview

Introduced the "clients" table to establish a reusable customer entity within the Booking Engine. This migration normalizes customer information into a dedicated domain model, allowing multiple booking transactions to reference the same client record while maintaining tenant isolation.

Technical Changes

- Client entity
  
  - Created the "clients" table to store customer information independently from booking transactions.

- Entity relationship
  
  - Established a foreign key relationship between "clients.tenant_id" and "tenants.id", ensuring every client belongs to a single tenant.

- Schema definition
  
  - Added client attributes including "name", "phone", "telegram_chat_id", "created_at", and "updated_at".

- Business integrity
  
  - Applied composite unique constraints on ("tenant_id", "phone") and ("tenant_id", "telegram_chat_id") to prevent duplicate client identifiers within the same tenant.

- Communication model
  
  - Stored messaging platform identifiers as optional communication attributes rather than primary customer identifiers, allowing future support for additional communication channels.

Validation

- The "clients" table was created successfully.
- Foreign key relationships to the "tenants" table were verified.
- Duplicate phone numbers and Telegram Chat IDs within the same tenant were rejected by PostgreSQL.
- Identical client identifiers remained valid across different tenants.

Current Capabilities

- Maintain reusable customer records for each tenant.
- Associate multiple booking transactions with a single client.
- Prevent duplicate client identifiers within the same business.
- Support future multi-channel communication without changing the customer data model.

Next Step

- Create the "bookings" table to connect tenants, clients, services, and resources into the core booking transaction model.
