# WhatsApp-Bulk-Sender-AI-Reply-Agent-n8n-Workflow-
An enterprise-grade automation workflow built in n8n that combines a high-volume **WhatsApp Bulk Messaging System** with an autonomous **AI Sales &amp; Support Reply Agent** to handle thousands of customer inquiries instantly.
## 🎯 Problem Solved
Managing customer outreach while handling massive influxes of incoming direct messages (e.g., 1,000+ customer inquiries from ad campaigns) causes delayed responses, high overhead costs, and lost sales opportunities. 

This hybrid workflow solves both sides of the problem:
1. **Outbound:** Broadcasts personalized WhatsApp marketing or transactional notifications to a bulk list of contacts without manual effort.
2. **Inbound:** Deploys an autonomous AI Agent that intercept incoming user replies, answers FAQs (pricing, size, location), and acts as a 24/7 sales representative.

---

## ⚡ Workflow Architecture

[ Outbound Trigger ] → Loop List → [ Send Bulk WhatsApp Message ]

[ Inbound Webhook  ] → [ n8n AI Reply Agent ] → [ Smart Automated Response ]
---

## 🔧 Tech Stack
| Tool | Role |
| :--- | :--- |
| **n8n** | Core engine for branching, looping, and agent orchestration |
| **WhatsApp Business API** | Cloud API for sending and receiving messages via webhooks |
| **OpenAI (GPT-4o-mini)** | The brain managing customer interactions and intent analysis |
| **JavaScript (Code Node)** | Parses raw payload structures and formats target contact data |

---

## 📋 Key Features & Modules
* **🚀 Smart Bulk Broadcast:** Safely loops through contact queues to send structured templates or custom broadcast messages.
* **🤖 Autonomous Sales Agent:** Analyzes the context of incoming WhatsApp customer responses to deliver instant, personalized replies.
* **🛠️ Lead Guard Rails:** Configured to handle fallback queries gracefully and format responses nicely for chat interfaces.

---

## 🚀 Setup Instructions

### Prerequisites
* n8n instance (Self-hosted or Cloud) with Advanced AI features enabled.
* Meta Developer App with **WhatsApp Business API** access configured.
* OpenAI API Key or a compatible LLM provider.

### Steps to Deploy
1.  **Import:** Download and import `WhatsApp_Bulk_and_AI_Agent.json` into your n8n workspace.
2.  **WhatsApp Credentials:** Set up your permanent system user access token and Phone Number ID in the WhatsApp nodes.
3.  **LLM Configuration:** Open the OpenAI Chat Model node and bind your API key.
4.  **Data Ingestion:** For bulk sending, connect your data source (Google Sheets, PostgreSQL, or Odoo) to the input trigger of the bulk loop.
5.  **Webhook Setup:** Configure the incoming webhook URL in your Meta Developer Dashboard to route live messages to n8n.

---

## 📁 Repository Structure
```bash
whatsapp-bulk-ai-agent/
├── WhatsApp_Bulk_and_AI_Agent.json # The clean n8n hybrid workflow file (Import this)
├── workflow-canvas-preview.png     # Visual screenshot of the hybrid pipeline
└── README.md                       # Project documentation
👤 Author
Asem Ahmed — AI Automation Engineer
