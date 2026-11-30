# 🚀 n8n Automation Projects

### AI Automation | AI Agents | RAG Systems | Workflow Integration

Welcome to my **n8n Automation Portfolio**!

This repository showcases hands-on projects built using **n8n**, focusing on AI-powered automation, intelligent agents, API integrations, and practical business workflow solutions.

Each project demonstrates how automation and AI technologies can be combined to streamline processes, improve information accessibility, and solve real-world business problems.

---

## 👩‍💻 About This Portfolio

This repository documents my practical experience in designing, building, testing, and documenting automation workflows.

My focus areas include:

- **AI Agents** — Building intelligent assistants that use tools and external data.
- **Retrieval-Augmented Generation (RAG)** — Creating AI systems that answer questions using document-based knowledge.
- **Workflow Automation** — Connecting applications and automating repetitive processes.
- **API Integrations** — Connecting services and exchanging data between systems.
- **Vector Databases** — Implementing semantic search and AI knowledge retrieval.
- **Business Process Automation** — Developing solutions for practical business use cases.
- **CRM Automation** — Automating lead qualification, customer data management, and sales notifications.
- **Quality Assurance** — Testing workflow functionality, conditional logic, data validation, and business rules.

---

## 📂 Featured Projects

| Project | Business Use Case | Status |
|---|---|---|
| 01 — TechNova RAG AI Chatbot | AI-powered knowledge base assistant | ✅ Completed |
| 02 — SmartLead AI | AI lead qualification and CRM automation | ✅ Completed |

---

### 01 — 🤖 TechNova RAG AI Chatbot

**AI-Powered Company Knowledge Base Assistant**

A Retrieval-Augmented Generation (RAG) chatbot that allows users to ask questions about company policies and receive responses grounded in information retrieved from PDF documents.

**Technologies:** n8n · OpenAI GPT-5 mini · Supabase · Google Drive · PostgreSQL / pgvector

**Key Features:**

- PDF document ingestion from Google Drive
- Automated document text extraction and chunking
- OpenAI vector embedding generation
- Supabase vector database storage
- Semantic document retrieval
- AI Agent with conversational memory
- Document-grounded question answering
- Handling of questions unsupported by available documents

**Project Highlights:**

- Two connected n8n workflows
- Three successfully stored document chunks and embeddings in the demonstration
- Successful vector similarity search
- Tested chatbot responses and follow-up questions
- Workflow JSON exports and architecture screenshots included

**Status:** ✅ Completed Working Prototype

### 📖 [View TechNova RAG AI Chatbot Project](projects/01-technova-rag-ai-chatbot/)

The project folder contains detailed documentation, workflow JSON files, architecture screenshots, setup instructions, and testing results.

> **Note:** TechNova Solutions is a fictional company used for educational and portfolio demonstration purposes.

---

### 02 — 🎯 SmartLead AI: Lead Qualification & CRM Automation

**AI-Powered Lead Qualification and Sales Workflow Automation**

An intelligent automation system that captures business inquiries, validates customer information, evaluates buying intent, scores potential customers, and automatically manages CRM records.

The workflow classifies leads as Hot, Warm, or Cold based on their estimated budget, project timeline, and buying intent, allowing sales teams to prioritize high-value opportunities.

**Technologies:** n8n · OpenAI GPT-5 mini · Google Sheets · Gmail · n8n Forms · Structured Output Parser

**Key Features:**

- Automated lead capture through n8n Forms
- Customer data normalization and validation
- AI-powered lead scoring from 0 to 100
- Structured AI output with qualification reasoning
- Hot, Warm, and Cold lead classification
- Email-based duplicate detection
- Automated Google Sheets CRM record creation
- Conditional lead routing
- Automated HTML email alerts for Hot Leads
- CRM notification status updates
- Follow-up and nurture queue management

**Lead Qualification and Routing:**

| Classification | Score | Automated Action |
|---|---:|---|
| 🔥 Hot Lead | 75–100 | Send Gmail notification and update CRM |
| 🌤️ Warm Lead | 40–74 | Mark as Follow-up Required |
| ❄️ Cold Lead | 0–39 | Add to Nurture Queue |

**Project Highlights:**

- Automated lead qualification and CRM workflow
- AI scoring based on three business qualification criteria
- Successfully demonstrated all three lead classifications
- Verified duplicate prevention during sequential submissions
- Automated HTML email notification for a Hot Lead
- Five core QA scenarios checked
- Workflow debugging and successful configuration retesting
- Workflow JSON export and testing screenshots included

**Sample QA Results:**

| Test Scenario | Actual Result | Status |
|---|---|---|
| Hot Lead | Score 90; Gmail notification sent through node tests | Passed |
| Warm Lead | Score 60; Follow-up Required after fix and retest | Passed |
| Cold Lead | Score 5; Nurture Queue | Passed |
| Duplicate Lead | No additional CRM record created | Passed |
| Invalid Email | Rejected by form-level validation | Passed |

**Status:** ✅ Completed Working Prototype

### 📖 [View SmartLead AI Project](projects/02-smartlead-ai-qualification/)

The project folder contains detailed documentation, workflow architecture, AI scoring rules, workflow JSON, CRM screenshots, email notification examples, and QA testing results.

> **Note:** All customer records used in this project are fictional. Warm and Cold lead routing currently manages CRM statuses rather than automated email campaigns. Testing limitations and future improvements are documented in the project README.

---

## 🛠️ Technologies & Tools

| Technology | Application |
|---|---|
| n8n | Workflow automation and orchestration |
| OpenAI | Language models, AI qualification, and text embeddings |
| Supabase | Vector database and document retrieval |
| PostgreSQL / pgvector | Semantic similarity search |
| Google Drive | Cloud document storage |
| Google Sheets | CRM database and customer record management |
| Gmail | Automated HTML email notifications |
| n8n Forms | Lead capture and form validation |
| AI Agents | Tool-based AI assistance |
| RAG | Document-grounded AI responses |
| Structured Output Parser | Structured AI-generated responses |
| REST APIs | Application integration |
| Conditional Logic | Workflow branching and business rule implementation |

---

## 🧠 Skills Demonstrated

- AI workflow automation
- AI agent development
- Retrieval-Augmented Generation (RAG)
- Prompt engineering
- Structured AI output
- Vector database integration
- Semantic search and document retrieval
- Lead scoring and classification
- CRM automation
- Data normalization and validation
- Duplicate detection
- Conditional workflow routing
- Automated email notifications
- Workflow debugging and troubleshooting
- Functional and scenario-based QA testing
- Technical documentation
- GitHub portfolio management

---

## 🏗️ Repository Structure

```text
n8n-automation-projects/
│
├── README.md
│
└── projects/
    │
    ├── 01-technova-rag-ai-chatbot/
    │   ├── README.md
    │   │
    │   ├── workflows/
    │   │   ├── 01-document-ingestion.json
    │   │   └── 02-ai-chatbot.json
    │   │
    │   └── screenshots/
    │       ├── 01-document-ingestion.png
    │       └── 02-ai-chatbot.png
    │
    └── 02-smartlead-ai-qualification/
        ├── README.md
        │
        ├── workflows/
        │   └── 01-smartlead-ai-qualification.json
        │
        └── screenshots/
            ├── 01-smartlead-workflow.png
            ├── 02-crm-results.png
            ├── 03-hot-lead-alert.png
            └── 04-invalid-email-validation.png
```

Additional projects will be added as they are developed and tested.

---

## 📊 Portfolio Highlights

| Metric | Current Portfolio |
|---|---:|
| Completed Projects | 2 |
| n8n Workflow Exports | 3 |
| Documented Business Use Cases | 2 |
| AI-Powered Projects | 2 |
| SmartLead Core QA Scenarios | 5 |
| Project Documentation | Included |
| Workflow Architecture Screenshots | Included |

---

## 🎯 Portfolio Goals

This portfolio aims to demonstrate:

1. Practical n8n workflow development.
2. AI integration and agent orchestration.
3. End-to-end automation implementation.
4. Database and API integration.
5. Workflow debugging, testing, and validation.
6. Clear technical documentation.
7. Reusable automation solutions for business scenarios.
8. AI-powered decision-making and business workflow optimization.
9. Practical CRM and sales process automation.

---

## 🔒 Security & Best Practices

The projects in this repository are intended for educational and portfolio demonstration purposes.

- API keys and credentials are not intentionally included in public workflow files.
- Workflow imports may require additional configuration.
- Sensitive company information should never be committed to public repositories.
- Example data may be fictional or anonymized.
- Demonstration workflows may require additional security and monitoring before production deployment.
- AI-generated results should be validated before being used in critical business processes.
- Workflow limitations and future improvements are documented where applicable.

---

## 🚀 Upcoming Projects

Future projects may explore:

- AI-powered customer support automation
- Automated email processing and classification
- Intelligent document processing
- Automated customer follow-up campaigns
- Advanced CRM integrations
- Multi-step business automation
- AI agents with external tools
- Automated reporting and business insights

---

## 📬 Connect

Interested in AI automation, n8n workflows, and practical AI solutions?

Explore the projects in this repository to see implementation details, workflow architecture, and documented results.

---

⭐ **Thanks for visiting my n8n Automation Portfolio!**

*Built with curiosity, continuous learning, and a focus on practical automation solutions.*
