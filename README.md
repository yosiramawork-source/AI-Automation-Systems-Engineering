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
