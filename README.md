# 🚀 JavaScript Automation Journey

A 90-day engineering log focused on building an AI-assisted appointment booking engine. This repository tracks the implementation of backend workflows, payload normalization, and data ingestion layers.

---

## 🛠️ Tech Stack
- **Runtime:** Node.js
- **Automation:** n8n (Self-hosted)
- **LLM Integration:** Google Gemini API
- **Environment:** Termux (Linux CLI)
- **Version Control:** Git & GitHub

---

## 📅 System Logs

### 📂 Project 1: AI Appointment Booking Engine
*Status: Active Development*

#### Day 3: Data Persistence & Google Sheets Integration
Completed the first end-to-end workflow by integrating Google Sheets as a persistent storage layer and resolving data mapping issues between the LLM output and downstream nodes.

##### ⚙️ Technical Implementation:
* **Storage Integration:** Connected Google Sheets to the workflow using append operations, storing extracted booking data (`Nama`, `Tanggal`, `Jam`) as structured records.
* **Expression Debugging:** Resolved an expression mapping issue caused by differences between the JSON field names returned by the LLM and the field names expected by downstream nodes. Updated the extraction logic to explicitly parse values using `JSON.parse()`.
* **Spreadsheet Cleanup:** Fixed row insertion inconsistencies caused by existing sheet formatting and restored expected append behavior.

##### ⚠️ Current Scope & Limitations:
* The workflow now supports a complete end-to-end flow: webhook ingestion → payload preprocessing → LLM extraction → Google Sheets storage.
* Records are currently appended without validation. Availability checking, duplicate detection, and booking conflict prevention have not yet been implemented.

---

#### Day 2: Payload Preprocessing & LLM Parsing
Implemented a text preprocessing layer and integrated Google Gemini API to extract structured JSON objects from informal chat messages.

##### ⚙️ Technical Implementation:
* **Data Normalization:** Developed a JavaScript node using modern block-scoped variables (`const`/`let`) and string manipulation (`startsWith()`) to format inbound phone numbers to international standards (`+`).
* **Relative Date Resolution:** Passed localized execution timestamps (`new Date().toLocaleString()`) into n8n expressions, giving the LLM a temporal anchor to accurately resolve relative terms like "besok" or "lusa".
* **Structured JSON Extraction:** Configured the Google Gemini node with specific schema constraints to parse unstructured text into a clean key-value object (`nama`, `tanggal`, `jam`) without conversational prose.

##### ⚠️ Current Scope & Limitations:
* The workflow currently only handles raw text ingestion, string normalization, and initial LLM token extraction.
* Database storage, calendar synchronization, and concurrency conflict handling are not yet implemented.

---

#### Day 1: Webhook Ingestion & Payload Handling
Set up the initial HTTP data ingestion layer using an event-driven Webhook architecture to avoid the resource overhead of polling.

##### ⚙️ Technical Implementation:
* **Endpoint Configuration:** Created a sandbox listener endpoint (`/webhook-test/`) in n8n to receive incoming HTTP POST requests.
* **Traffic Simulation:** Used `cURL` via Termux to simulate inbound customer payloads.
* **Schema Validation:** Defined basic JSON key-value pairs (`sender` and `message`) to verify initial payload structural compatibility.

##### 💻 Network Simulation Command:
```bash
curl -X POST [https://your-instance.n8n.cloud/webhook-test/booking](https://your-instance.n8n.cloud/webhook-test/booking) \
-H "Content-Type: application/json" \
-d '{"sender": "628123456789", "message": "Halo, saya mau booking slot buat besok jam 3 sore atas nama Budi"}'
