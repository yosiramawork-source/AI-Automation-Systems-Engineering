# 📂 Appointment Booking Engine

## 🔹 Workflow 001: Inbound Router & Session Gate

**Status:** Completed

**Type:** Workflow Orchestration

### Overview

Implemented the inbound routing workflow as the entry point of the Booking Engine. The workflow standardizes incoming requests, resolves client and session state, generates a deterministic request fingerprint, extracts intent using AI, and routes the prepared request to the appropriate business workflow.

### Technical Changes

- **Inbound normalization**
  - Converts channel-specific input into a standardized internal payload containing tenant, channel, user, message, timestamp, locale, and timezone information.

- **Request fingerprinting**
  - Generates a deterministic SHA256 request hash for request identification and idempotency processing.

- **Client resolution**
  - Reuses an existing client when available or creates a new client record when the inbound identity cannot be resolved.

- **Session management**
  - Expires outdated booking sessions and finds or creates the active session required for the current conversation.

- **AI intent parsing**
  - Converts natural language into structured intent and booking entities, including service, date, time, staff, notes, and confidence.

- **Intent routing**
  - Routes supported intents to their corresponding business workflows without performing booking decisions inside the router.

### Validation

- Inbound requests were normalized into a consistent payload structure.
- Request hashes were generated deterministically.
- Existing clients could be resolved and new clients created when required.
- Expired sessions were transitioned out of the active state.
- Existing active sessions could be reused.
- AI output was converted into structured intent and entity data.
- Supported intents were routed to the appropriate downstream workflow.

### Current Capabilities

- Accept inbound requests from supported communication channels.
- Produce a standardized internal request payload.
- Resolve client identity and conversation state.
- Generate request fingerprints for idempotency handling.
- Parse natural-language requests into structured intent data.
- Route requests without embedding booking business logic in the intake workflow.

### Next Step

- Implement the primary booking business workflow responsible for processing validated `create_booking` requests.
