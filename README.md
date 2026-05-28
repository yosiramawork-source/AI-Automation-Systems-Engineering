# 🚀 JavaScript Automation Journey

Welcome to my 90-day automation development logs. This repository documents the step-by-step engineering process, backend scripts, and asynchronous workflows designed to build an AI-Assisted Appointment & Booking Engine.

---

## 🛠️ Tech Stack & Infrastructure
- **Runtime Environment:** Node.js
- **Automation Core:** n8n (Self-hosted)
- **Development Environment:** Termux (Linux CLI)
- **Version Control:** Git & GitHub

---

## 📅 System Engineering Logs

### 📂 Project 1: AI Appointment & Booking Engine
*Status: Active Development | Focus: Backend Architecture & Data Ingestion*

#### Day 1: Asynchronous Ingestion (Webhooks & JSON Core)
Successfully implemented the initial data ingestion layer for the booking engine, choosing an event-driven Webhook approach over resource-heavy polling to optimize server resource utilization.

##### ⚙️ Technical Implementation:
* **Data Gateways:** Configured a sandbox listener endpoint (`/webhook-test/`) in n8n to capture real-time HTTP POST requests asynchronously.
* **Payload Handling:** Tested incoming data traffic simulation using `cURL` protocols via the Linux command line interface.
* **Schema Structure:** Implemented strict key-value pairs (`sender` and `message`) within the JSON payload to ensure structure compatibility before downstream parsing.

##### ⚠️ Current Scope & Limitations:
* The current architecture only handles raw text payload ingestion and schema verification. 
* State persistence, database storage, calendar synchronization, and concurrency conflict-handling logic are not yet implemented and are scheduled for subsequent development phases.

##### 💻 Network Simulation Command:
```bash
curl -X POST [https://your-instance.n8n.cloud/webhook-test/booking](https://your-instance.n8n.cloud/webhook-test/booking) \
-H "Content-Type: application/json" \
-d '{"sender": "628123456789", "message": "Booking request text here..."}'
