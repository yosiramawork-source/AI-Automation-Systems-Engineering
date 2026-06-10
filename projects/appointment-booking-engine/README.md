# 📂 Appointment Booking Engine

This project documents the development of an AI-assisted appointment booking workflow built with n8n, JavaScript, Google Gemini API, and Google Sheets.

## Project Overview

- **Status:** Active Development
- **Focus:** Backend Automation, Data Processing, and Booking Workflow Design

## Tech Stack

- **Runtime**
  - Node.js
- **Automation**
  - n8n (Self-hosted)
- **LLM Integration**
  - Google Gemini API
- **Storage**
  - Google Sheets
- **Environment**
  - Termux (Linux CLI)
- **Version Control**
  - Git & GitHub

## Development Log

## Day 12: Idempotency Layer Implementation

### Overview

Completed the idempotency layer to prevent duplicate booking submissions from creating duplicate records. The workflow can now distinguish between repeated requests from the same customer and genuine scheduling conflicts involving different customers.

### Technical Changes

- **Duplicate Request Detection**
  - Added logic to identify repeated booking submissions based on booking ownership and booking slot information.
  - Extended validation beyond schedule matching to include customer identification.

- **Workflow Routing Update**
  - Introduced a dedicated workflow path for duplicate booking requests.
  - Duplicate requests bypass database write operations while continuing through the customer notification flow.

- **Response Flow Alignment**
  - Updated response generation to support multiple workflow routes while maintaining consistent customer notifications.

### Validation

- Verified that repeated booking submissions from the same customer do not create additional records.
- Verified that scheduling conflicts involving different customers continue to be detected correctly.
- Confirmed end-to-end workflow execution from booking request through notification delivery.

### Current Capabilities

- Booking ingestion and parsing.
- Conflict detection.
- Duplicate request protection.
- Database persistence using Schema V2.
- Telegram notification delivery.

### Next Step

- Implement booking reschedule handling.
- Implement booking cancellation handling.
- Introduce record updates based on booking identifiers.
- Extend booking lifecycle management beyond initial creation.

----

## Day 11: Idempotency Layer Design (Work in Progress)

### Overview

Started implementing an idempotency layer to distinguish duplicate booking submissions from genuine scheduling conflicts. The goal is to prevent repeated requests from generating unnecessary conflict responses or duplicate records.

### Technical Changes

- **Duplicate Detection Design**
  - Began extending the conflict detection workflow to evaluate booking ownership in addition to booking time availability.
  - Introduced logic intended to compare incoming booking requests against existing records.

- **Workflow Routing Update**
  - Added a dedicated decision path for duplicate booking scenarios.
  - Planned routing allows duplicate requests to bypass conflict handling and follow an alternative response flow.

- **Data Validation Review**
  - Reviewed database field mappings required for duplicate request identification.
  - Identified dependencies between booking ownership data and conflict evaluation logic.

### Validation

- Initial implementation was tested.
- Duplicate request detection did not behave as expected during validation.
- End-to-end verification of the idempotency layer was not completed.

### Current Capabilities

- Booking ingestion and parsing.
- Conflict detection based on booking schedule.
- Database persistence using Schema V2.
- Telegram notification delivery.

### Next Step

- Complete duplicate request validation logic.
- Verify routing behavior for repeated booking submissions.
- Confirm that duplicate requests do not generate conflict responses or duplicate records.

----

## Day 10 : Database Schema V2 Integration

### Overview

Completed the migration to Database Structure V2 and aligned the workflow with the updated booking schema. The new structure introduces additional metadata req nouired for future booking management features.

### Technical Changes

- **Database Schema Upgrade**
  - Implemented a new booking structure containing:
    - ID
    - Nama
    - Nomor WA
    - Layanan
    - Tanggal Booking
    - Jam Booking
    - Status
    - Created At

- **Workflow Alignment**
  - Updated workflow components to reference the new schema structure.
  - Adjusted conflict detection logic to work with renamed booking fields.

- **Identifier Generation**
  - Introduced timestamp-based identifiers for booking records.
  - Added automatic creation timestamps for new entries.

- **Response Layer Update**
  - Updated dynamic response generation to use data produced by the V2 database schema.
  - Ensured booking confirmation messages remain synchronized with stored records.

### Validation

- Verified successful record creation using the V2 schema.
- Confirmed booking data is stored with all required fields.
- Confirmed workflow execution from booking submission through notification delivery.

### Current Capabilities

- Booking ingestion and parsing.
- Conflict detection.
- Database persistence using Schema V2.
- Dynamic booking notifications through Telegram.

### Next Step

- Implement duplicate request protection.
- Prevent repeated booking submissions from generating duplicate records.
- Prepare the workflow for advanced booking state management.

----

## Day 9: Database Schema Migration (Work in Progress)

### Overview

Started migrating the booking database structure from the initial schema to a more extensible format intended to support future booking management features.

### Technical Changes

- **Database Schema Update**
  - Defined a new booking structure containing:
    - ID
    - Nama
    - Nomor WA
    - Layanan
    - Tanggal Booking
    - Jam Booking
    - Status
    - Created At

- **Workflow Refactoring**
  - Began updating workflow components to align with the new database schema.
  - Started adjusting conflict detection logic to reference the updated field structure.

- **Compatibility Review**
  - Identified required field remapping for Google Sheets operations after schema changes.

### Validation

- New database structure was created.
- Workflow migration was not completed during this session.
- End-to-end testing was not completed.
- No new user-facing functionality was added.

### Current Capabilities

- Existing booking workflow remains under schema migration.
- Telegram notification flow from previous phases remains unchanged.
- Database V2 implementation is currently in progress.

### Next Step

- Complete Google Sheets field remapping.
- Restore workflow compatibility with the updated schema.
- Add booking identifiers and creation timestamps.
- Perform end-to-end validation after migration is completed.

----

## Day 8: Notification Layer Integration

### Overview

Integrated Telegram as the outbound notification channel for booking decisions.

### Technical Implementation

- Added Telegram Bot API integration.
- Connected both workflow routes (available slot and conflicting slot) to a unified notification layer.
- Implemented dynamic response delivery using generated `pesanBalasan` payloads.

### Validation

- Executed end-to-end workflow testing.
- Verified successful message delivery for:
  - Available booking scenarios.
  - Scheduling conflict scenarios.

### Current System Capabilities

- Webhook ingestion
- Data normalization
- LLM-based extraction
- Google Sheets persistence
- Conflict detection
- Conditional routing
- Telegram notifications

### Next phase

- Expand database schema.
- Introduce booking identifiers.
- Prepare calendar synchronization workflow.

----

## Day 7: Response Contract Standardization & Messaging Strategy

Implemented standardized workflow outputs and defined the outbound messaging strategy for future customer communication.

### Technical Implementation

- **Success Route Contract**
  - Added a `statusBooking` field to the successful booking path.
  - Assigned the value `Pending` to indicate that a booking has been recorded and is awaiting customer confirmation.
  - Continued using dynamic response generation based on booking data (`nama`, `tanggal`, `jam`).

- **Conflict Route Contract**
  - Added a `statusBooking` field to the scheduling conflict path.
  - Assigned the value `Rejected` when a requested slot is already occupied.
  - Generated a dedicated response message informing the customer that the requested booking time is unavailable.

- **Output Standardization**
  - Standardized workflow outputs into two primary fields:
    - `pesanBalasan`
    - `statusBooking`
  - Established a consistent data contract for future integrations and downstream workflow processing.

### Engineering Decisions

- **Telegram Development Environment**
  - Selected Telegram Bot API as the initial messaging platform during the development phase.
  - Reduced setup complexity compared to WhatsApp integrations.
  - Enabled faster testing and debugging of workflow logic without dependency on external gateway providers.

- **Controlled Testing Approach**
  - Avoided large-scale dummy data generation.
  - Focused on targeted scenario testing using a limited set of representative booking records.
  - Preserved data quality for upcoming scheduling and calendar integration phases.

### Current Scope & Limitations

- The workflow now produces standardized booking responses and booking status values.
- Message delivery to external messaging platforms has not yet been implemented.
- Customer confirmation flows and outbound messaging automation remain under development.

### Next Development Target

- Create and configure a Telegram Bot.
- Integrate Telegram nodes into the workflow.
- Deliver dynamic booking responses to end users through Telegram.

----

## Day 6: Conditional Response Generation

Implemented the first response layer of the booking workflow by generating dynamic customer-facing messages based on booking validation results.

### Technical Implementation

- **Success Response Node**
  - Added an Edit Fields node after the successful booking path.
  - Generated a dynamic `pesanBalasan` field containing booking confirmation details.
  - Utilized runtime booking data (`nama`, `tanggal`, `jam`) to construct personalized confirmation messages.

- **Conflict Response Node**
  - Added an Edit Fields node on the conflict detection route.
  - Generated a dynamic `pesanBalasan` field informing customers that the requested time slot is unavailable.
  - Prepared the workflow for future rescheduling and alternative slot recommendations.

- **Conditional Routing**
  - Leveraged the existing IF node to separate successful bookings from scheduling conflicts.
  - Ensured each execution path produces a dedicated response payload before external delivery.

### Current Scope & Limitations

- The workflow can now generate different responses for successful and conflicting bookings.
- Response generation currently remains inside n8n and is not yet delivered to external messaging platforms.
- WhatsApp Gateway integration and outbound message delivery are planned for the next development phase.

### Development Notes

- Verified successful execution of both response-generation paths.
- Confirmed that the `pesanBalasan` property is dynamically generated according to the booking validation result.
- Prepared the workflow structure for future integration with an HTTP Request node and external WhatsApp APIs.

----

### Day 5: Booking Conflict Detection & Validation Layer

- **Status:** Completed
- **Focus:** Database validation and booking conflict detection

#### Technical Implementation

- **Database Read Layer:**
  - Added a Google Sheets "Get Many Rows" operation to retrieve existing booking records before insertion.

- **Conflict Detection Logic:**
  - Implemented a JavaScript validation layer using `Array.some()` to compare incoming booking requests against existing records.
  - Added boolean output (`isBentrok`) for downstream workflow routing.

- **Conditional Routing:**
  - Added an IF node to separate valid bookings from conflicting bookings.
  - Conflicting requests are blocked before reaching the storage layer.

- **Data Sanitization:**
  - Normalized date values by removing separator characters (`-` and `/`) before comparison.
  - Implemented tolerant time matching to handle formatting differences generated by Google Sheets.

#### Debugging Notes

- Fixed field-name mismatches caused by case sensitivity (`Tanggal` vs `tanggal`).
- Corrected variable naming inconsistencies in the conflict detection node.
- Fixed object key naming issues affecting downstream node references.

#### Current Scope

- Supports:
  - Webhook ingestion
  - Payload preprocessing
  - LLM extraction
  - Google Sheets persistence
  - Booking conflict detection

#### Remaining Work

- Calendar synchronization
- Booking availability management
- Customer notification workflow
- State management and retry handling

----

### Day 4: Booking Conflict Detection Logic

Implemented the first conflict detection layer by comparing incoming booking requests against existing records stored in Google Sheets.

#### Technical Implementation

- **Database Read Operation:** Added a Google Sheets node using the **Get Many Rows** operation to retrieve existing booking records before processing new requests.
- **Conflict Detection Logic:** Implemented a JavaScript Code node configured with **Run Once for All Items** to evaluate all booking records in a single execution.
- **Record Comparison:** Used the JavaScript `Array.some()` method to compare incoming booking requests against existing records based on matching `Tanggal` and `Jam` values.
- **Output Aggregation:** Combined booking data from the Gemini extraction layer with normalized customer phone numbers to create a structured output for downstream decision nodes.

#### Current Scope & Limitations

- The workflow can now detect booking conflicts based on date and time comparisons.
- Automated routing through IF nodes and conflict resolution handling have not yet been implemented.

---

### Day 3: Data Persistence & Google Sheets Integration

Completed the first storage-enabled workflow by integrating Google Sheets as a persistence layer and resolving data mapping issues between the LLM output and downstream nodes.

#### Technical Implementation

- **Storage Integration:** Connected Google Sheets to the workflow using append operations, storing extracted booking data (`Nama`, `Tanggal`, `Jam`) as structured records.
- **Expression Debugging:** Resolved an expression mapping issue caused by differences between the JSON field names returned by the LLM and the field names expected by downstream nodes. Updated the extraction logic to explicitly parse values using `JSON.parse()`.
- **Spreadsheet Cleanup:** Fixed row insertion inconsistencies caused by existing sheet formatting and restored expected append behavior.

#### Current Scope & Limitations

- The workflow now supports a complete flow from webhook ingestion to Google Sheets storage.
- Records are currently appended without validation.
- Availability checking, duplicate detection, and booking conflict prevention have not yet been implemented.

---

### Day 2: Payload Preprocessing & LLM Parsing

Implemented a text preprocessing layer and integrated Google Gemini API to extract structured JSON objects from informal chat messages.

#### Technical Implementation

- **Data Normalization:** Developed a JavaScript node using modern block-scoped variables (`const` and `let`) and string manipulation (`startsWith()`) to format inbound phone numbers to international standards (`+`).
- **Relative Date Resolution:** Passed localized execution timestamps (`new Date().toLocaleString()`) into n8n expressions, giving the LLM a temporal anchor to accurately resolve relative terms such as "besok" and "lusa".
- **Structured JSON Extraction:** Configured the Google Gemini node with schema constraints to parse unstructured text into a clean key-value object (`nama`, `tanggal`, `jam`) without conversational responses.

#### Current Scope & Limitations

- The workflow currently handles raw text ingestion, string normalization, and initial LLM extraction.
- Database storage, calendar synchronization, and booking conflict handling were not yet implemented at this stage.

---

### Day 1: Webhook Ingestion & Payload Handling

Set up the initial HTTP ingestion layer using an event-driven Webhook architecture to avoid the resource overhead associated with polling.

#### Technical Implementation

- **Endpoint Configuration:** Created a sandbox listener endpoint (`/webhook-test/`) in n8n to receive incoming HTTP POST requests.
- **Traffic Simulation:** Used `cURL` via Termux to simulate inbound customer payloads.
- **Schema Validation:** Defined basic JSON key-value pairs (`sender` and `message`) to verify payload structure compatibility.

#### Network Simulation Command

```bash
curl -X POST https://your-instance.n8n.cloud/webhook-test/booking \
-H "Content-Type: application/json" \
-d '{"sender": "628123456789", "message": "Halo, saya mau booking slot buat besok jam 3 sore atas nama Budi"}'
```
