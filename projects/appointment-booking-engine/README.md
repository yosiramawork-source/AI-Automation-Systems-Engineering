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

## 📅 Day 6: Notification Layer Integration & End-to-End Workflow Validation

### Overview

Integrated a Telegram-based notification layer into the booking workflow and completed the first end-to-end validation of the system.

The workflow can now process an incoming booking request, extract structured data using Gemini, validate scheduling conflicts against existing records, and deliver a context-aware response message through Telegram.

### Technical Implementation

- **Notification Integration**
  - Added a Telegram node as the outbound communication layer.
  - Unified both workflow outcomes (available slot and conflicting slot) into a single notification endpoint.

- **Dynamic Response Handling**
  - Connected previously generated `pesanBalasan` outputs from both routing paths.
  - Enabled automatic delivery of booking confirmation or conflict notification messages based on workflow results.

- **Credential & Access Configuration**
  - Configured Telegram Bot API credentials.
  - Established chat authorization requirements and validated message delivery to target accounts.

### Validation & Testing

- Executed end-to-end testing using simulated booking requests through `cURL`.
- Verified successful execution across all major workflow components:

  - Webhook Ingestion
  - Data Normalization
  - Gemini Parsing
  - Google Sheets Lookup
  - Conflict Detection
  - Conditional Routing
  - Telegram Notification

- Confirmed successful delivery of dynamically generated messages to Telegram.

### Bugs & Resolutions

- **Telegram Chat Target Issue**
  - Initial message delivery failed because the destination identifier was incorrectly configured.
  - Resolved by retrieving and using the correct Telegram Chat ID.

- **Bot Access Restriction**
  - Telegram bots cannot initiate conversations with users who have never interacted with the bot.
  - Resolved by activating the bot through an initial `/start` interaction.

### Current System Capabilities

The workflow currently supports:

- Incoming booking requests via Webhook
- Phone number normalization
- Natural language booking extraction through Gemini
- Google Sheets data persistence
- Scheduling conflict detection
- Conditional decision routing
- Automated Telegram notifications

### Next Phase

- Expand database structure to support additional booking metadata.
- Introduce booking identifiers and operational status fields.
- Prepare the data model for calendar synchronization and business workflow expansion.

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
