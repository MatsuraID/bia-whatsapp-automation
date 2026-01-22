# BIA - AI-Powered WhatsApp Customer Service Automation

<p align="center">
  <img src="docs/images/architecture-diagram.svg" alt="BIA Architecture" width="600">
</p>

**BIA** (Business Intelligence Assistant) is an intelligent customer service automation system built with **n8n** that handles WhatsApp conversations for a dental clinic. It uses AI-powered conversational agents to qualify leads, schedule appointments, and seamlessly escalate to human agents when needed.

## Features

- **AI-Powered Conversations**: Natural language processing using OpenAI and Google Gemini for understanding customer intent
- **Voice Message Support**: Automatic transcription of audio messages using OpenAI Whisper
- **Lead Qualification**: Intelligent customer qualification through conversational flows
- **Appointment Scheduling**: Automated scheduling with real-time availability checking
- **CRM Integration**: Automatic lead creation and management in Kommo CRM
- **Human Escalation**: Smart handoff to human agents for complex inquiries
- **RAG (Retrieval-Augmented Generation)**: Context-aware responses using Supabase vector store
- **Session Memory**: Redis-based conversation memory for context continuity

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              WhatsApp (Evolution API)                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         01-main-orchestrator                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐  ┌──────────────────┐   │
│  │   Webhook   │→ │  Lead Check  │→ │   Message   │→ │   AI Agent       │   │
│  │  (Trigger)  │  │  (Supabase)  │  │   Router    │  │  (Orchestrator)  │   │
│  └─────────────┘  └──────────────┘  └─────────────┘  └──────────────────┘   │
│                                                              │               │
│                           ┌──────────────────────────────────┼───────────┐   │
│                           │                                  │           │   │
│                           ▼                                  ▼           ▼   │
│  ┌─────────────────┐  ┌──────────────────┐  ┌─────────────────────────────┐ │
│  │ Audio→Whisper   │  │  Redis Memory    │  │     RAG (Supabase)         │ │
│  │ (Transcription) │  │  (Context)       │  │     Vector Store           │ │
│  └─────────────────┘  └──────────────────┘  └─────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                        │
           ┌────────────────────────────┼────────────────────────────┐
           │                            │                            │
           ▼                            ▼                            ▼
┌─────────────────────┐  ┌─────────────────────────┐  ┌─────────────────────┐
│ 02-create-patient   │  │ 04-get-availability     │  │ 03-human-escalation │
│ (Clinicorp API)     │  │ (Clinicorp API)         │  │ (Kommo CRM)         │
└─────────────────────┘  └─────────────────────────┘  └─────────────────────┘
           │                            │
           │                            ▼
           │             ┌─────────────────────────┐
           │             │ 05-schedule-appointment │
           │             │ (Clinicorp + Kommo)     │
           └─────────────┴─────────────────────────┘
```

## Tech Stack

| Component | Technology |
|-----------|------------|
| Workflow Automation | n8n |
| AI/LLM | OpenAI GPT, Google Gemini 2.5 Pro |
| Voice Transcription | OpenAI Whisper |
| Vector Database | Supabase (pgvector) |
| Session Memory | Redis |
| CRM | Kommo |
| Medical System | Clinicorp |
| Messaging | Evolution API (WhatsApp) |
| Database | PostgreSQL (Supabase) |

## Workflows

### 01 - Main Orchestrator (`01-main-orchestrator.json`)
The central workflow that:
- Receives WhatsApp messages via Evolution API webhook
- Routes audio messages to transcription
- Manages conversation memory with Redis
- Uses RAG for context-aware responses
- Orchestrates sub-workflows for specific tasks

### 02 - Create Patient (`02-create-patient.json`)
Creates patient records in Clinicorp when a lead is ready to schedule:
- Collects patient information (name, email, CPF, birthdate)
- Creates patient via Clinicorp REST API
- Updates lead record in Supabase

### 03 - Human Escalation (`03-human-escalation.json`)
Handles cases requiring human intervention:
- Updates lead status in Kommo CRM
- Notifies human agents
- Returns appropriate response to customer

### 04 - Get Availability (`04-get-availability.json`)
Queries available appointment slots:
- Fetches available times from Clinicorp API
- Filters by morning/afternoon preference
- Formats response for WhatsApp display

### 05 - Schedule Appointment (`05-schedule-appointment.json`)
Finalizes the booking:
- Creates appointment in Clinicorp
- Updates contact and lead in Kommo CRM
- Sends confirmation to customer

## Project Structure

```
bia-whatsapp-automation/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .env.example
├── .gitignore
├── workflows/
│   ├── 01-main-orchestrator.json
│   ├── 02-create-patient.json
│   ├── 03-human-escalation.json
│   ├── 04-get-availability.json
│   └── 05-schedule-appointment.json
├── docs/
│   ├── images/
│   │   └── architecture-diagram.svg
│   └── WORKFLOWS.md
└── knowledge-base/
    ├── Bia.docx
    ├── byo.docx
    └── dr.nykolas.docx
```

## Disclaimer

⚠️ **This repository is for portfolio/presentation purposes only.**

This project showcases a real-world automation system I built. The workflow files have been sanitized - all sensitive data (API keys, credentials, phone numbers, personal information) has been replaced with placeholder values.

**This is not intended for direct implementation.** If you're interested in building a similar system, feel free to use this as a reference for architecture and workflow design.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [n8n](https://n8n.io/) - Workflow automation platform
- [Evolution API](https://evolution-api.com/) - WhatsApp integration
- [Supabase](https://supabase.com/) - Backend infrastructure
- [OpenAI](https://openai.com/) - AI models
- [Google Gemini](https://deepmind.google/technologies/gemini/) - AI models

---

**Built with n8n and AI for BYO Clinic**
