# Appointment Booking Engine

## Overview

Appointment Booking Engine is an AI-assisted scheduling system designed for service-based businesses.

The system receives booking requests from messaging platforms, extracts booking information from natural language, validates business rules, checks resource availability, stores booking records in PostgreSQL, and sends automated responses back to users.

The architecture is designed as a configurable booking engine that can be adapted for different service businesses while sharing the same booking workflow and business rules.

---

## Current Status

- **Project Status:** Active Development
- **Current Phase:** Phase 2 — Database Architecture
- **Version:** V1
- **Architecture:** Multi-tenant
- **Primary Channel:** Telegram
- **Database:** PostgreSQL
- **Automation Platform:** n8n
- **AI Provider:** Google Gemini

---

## Tech Stack

- **Automation:** n8n
- **Runtime:** Node.js
- **Database:** PostgreSQL
- **AI:** Google Gemini
- **Messaging:** Telegram Bot API
- **Containerization:** Docker

---

## System Architecture

```text
Telegram
    ↓
Webhook Intake
    ↓
Input Normalization
    ↓
Load Tenant Configuration
    ↓
Load Conversation Session
    ↓
AI Extraction
    ↓
Validation Layer
    ↓
Availability Check
    ↓
Booking Transaction
    ↓
PostgreSQL
    ↓
Notification Layer
    ↓
Audit Logging
```

---

## Architecture Principles

- PostgreSQL is the system of record for all booking data.
- AI is responsible only for extracting structured information from user messages.
- Business validation is handled outside the AI layer.
- Booking availability is validated before creating a booking transaction.
- Business logic is independent from the messaging platform.
- The booking engine is configurable for different service-based businesses.

---

## Core Database Entities

### Core Domain

- tenants
- services
- resources
- working_hours
- availability_exceptions
- clients
- bookings

### Conversation

- booking_sessions

### Audit

- booking_events

### Reliability

- idempotency_keys

---

## Documentation

Project documentation is organized by development phase.

- Phase 0 — Infrastructure Foundation
- Phase 1 — Business Architecture
- Phase 2 — Database Architecture
- Phase 3 — SQL Layer
- Phase 4 — Workflow Architecture
- Phase 5 — AI Layer
- Phase 6 — Reliability
- Phase 7 — Production Features
- Phase 8 — Packaging

Detailed implementation progress is available in the `docs/` directory.

---

## Project Goal

Build a configurable AI Booking & Scheduling System that supports multiple service-based businesses through a shared booking engine, configurable business rules, and reusable workflow architecture.
