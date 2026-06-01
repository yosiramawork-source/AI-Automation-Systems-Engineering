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
