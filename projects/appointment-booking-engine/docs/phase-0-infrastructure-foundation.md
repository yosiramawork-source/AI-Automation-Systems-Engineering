# 📂 Appointment Booking Engine

## 🔹 Phase 0: Infrastructure Foundation

**Status:** Completed

### Overview

Established the local development infrastructure required for the Appointment Booking Engine. The environment was standardized using Docker to isolate core services and provide a reproducible foundation for future database, workflow, and AI development.

### Technical Changes

- **Containerized development environment**
  - Configured Docker Compose to orchestrate PostgreSQL and a self-hosted n8n instance.

- **Database infrastructure**
  - Provisioned PostgreSQL 17 with two isolated databases: `n8n` for workflow metadata and `booking_engine` for application data.

- **Workflow platform configuration**
  - Migrated n8n from the default SQLite database to PostgreSQL to centralize infrastructure management.

- **Development tooling**
  - Configured DBeaver for database administration and Visual Studio Code as the primary development environment.

- **Backup validation**
  - Verified PostgreSQL backup capability using `pg_dump` before application development began.

### Validation

- Docker services started successfully through Docker Compose.
- PostgreSQL accepted external connections from DBeaver.
- n8n operated using the PostgreSQL backend.
- Database separation between infrastructure and application data was confirmed.
- Backup generation completed successfully using `pg_dump`.

### Current Capabilities

- Reproducible local development environment.
- Self-hosted workflow orchestration platform.
- Dedicated application database ready for schema migrations.
- Verified database backup process.

### Next Step

- Define the business architecture of the Appointment Booking Engine.
- Begin database schema design through versioned SQL migrations.
