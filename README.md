# 🚀 JavaScript Automation Journey

Welcome to my 90-day automation engineering blueprint. This repository hosts production-ready automation workflows, backend logic scripts, and system integrations built to power an enterprise-grade AI Appointment & Booking Engine.

---

## 🛠️ Tech Stack & Infrastructure
- **Runtime Environment:** Node.js
- **Automation Core:** n8n (Self-hosted)
- **Development Environment:** Termux (Linux CLI)
- **Version Control:** Git & GitHub

---

## 📅 System Engineering Logs

### 📂 Project 1: AI Appointment & Booking Engine
*Status: In Progress | Focus: Backend Automation & AI Integration*

#### Day 1: Event-Driven Architecture (Webhooks & JSON Core)
Successfully engineered the primary entry point for the booking engine, transitioning from resource-heavy polling to an asynchronous, event-driven architecture using Webhooks.

##### 🔑 Key Frameworks Implemented:
* **Webhook Gateways:** Configured custom sandbox listener endpoints (`/webhook-test/`) to handle real-time HTTP POST requests.
* **Payload Transmission:** Orchestrated data injection using `cURL` protocols to simulate live customer traffic.
* **JSON Structure Validation:** Structured incoming payload definitions using strict key-value pairs (`sender` and `message`) to ensure schema compatibility before downstream processing.

#### 💻 Network Simulation Command:
```bash
curl -X POST [https://your-instance.n8n.cloud/webhook-test/booking](https://your-instance.n8n.cloud/webhook-test/booking) \
-H "Content-Type: application/json" \
-d '{"sender": "628123456789", "message": "Booking request text here..."}'
