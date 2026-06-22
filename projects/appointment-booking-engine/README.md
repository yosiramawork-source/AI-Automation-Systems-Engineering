# Appointment Booking Engine

## Overview

Appointment Booking Engine is an AI-assisted scheduling system designed for service-based businesses.

The system receives booking requests from chat platforms, extracts booking information from natural language messages, validates business rules, prevents duplicate bookings, stores records in PostgreSQL, and sends automated responses back to users.

The architecture is designed as a configurable booking engine that can be adapted for different service businesses such as clinics, salons, barbershops, consultants, tutors, and local service providers.

---

## Current Status

- **Status:** Active Development
- **Version:** V1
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
AI Extraction
    ↓
Validation Layer
    ↓
Booking Engine
    ↓
PostgreSQL
    ↓
Notification Layer
    ↓
Audit Logging
```

---

## Core Modules

### Step 1 - Database Foundation

- **Status:** Not Started
- Design PostgreSQL schema.
- Create booking-related tables.
- Define relationships and constraints.

### Step 2 - Ingestion Layer

- **Status:** Not Started
- Receive incoming messages through Telegram.
- Normalize inbound payloads.
- Standardize sender information.

### Step 3 - AI Extraction Layer

- **Status:** Not Started
- Extract booking information from natural language messages.
- Convert user messages into structured booking data.

### Step 4 - Validation Layer

- **Status:** Not Started
- Validate required fields.
- Validate booking dates and times.
- Validate business operating hours.

### Step 5 - Booking Engine

- **Status:** Not Started
- Check availability.
- Prevent duplicate bookings.
- Create booking transactions.

### Step 6 - Notification Layer

- **Status:** Not Started
- Send booking confirmations.
- Send booking rejection messages.
- Send reminder notifications.

### Step 7 - Audit & Logging

- **Status:** Not Started
- Store workflow events.
- Store validation results.
- Store error logs and retry information.

---

## Planned Database Tables

- **tenants**
- **services**
- **staff**
- **working_hours**
- **bookings**
- **booking_sessions**
- **booking_events**
- **idempotency_keys**

---

## Project Goal

Build a configurable AI Booking & Scheduling System that can be adapted for service-based businesses while maintaining a shared booking engine architecture.
