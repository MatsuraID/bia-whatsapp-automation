# Workflow Documentation

This document provides detailed technical documentation for each workflow in the BIA system.

---

## 01 - Main Orchestrator

**File:** `workflows/01-main-orchestrator.json`

### Purpose
The central hub that receives all incoming WhatsApp messages and orchestrates the conversation flow.

### Trigger
- **Type:** Webhook (POST)
- **Path:** `/evolutionBIA`
- **Source:** Evolution API

### Flow

```
Webhook → Lead Check → Message Type Router → AI Agent → Send Response
                              ↓
                    [Audio] → Whisper Transcription
```

### Key Components

| Node | Description |
|------|-------------|
| `Webhook` | Receives Evolution API webhook events |
| `lead_check` | Queries Supabase to check if lead exists |
| `Switch3` | Routes new vs existing leads |
| `Switch` | Routes audio vs text messages |
| `Convert to File` | Prepares audio for transcription |
| `Transcribe a recording` | OpenAI Whisper transcription |
| `Redis Chat Memory` | Maintains conversation context |
| `agent_orquestrador` | Main AI agent with system prompt |
| `RAG` | Vector store tool for context retrieval |
| `Enviar texto` | Sends response via Evolution API |

### AI Agent Configuration

- **Model:** OpenAI GPT
- **Session TTL:** 3600 seconds (1 hour)
- **Context Window:** 15 messages
- **Character Limit:** 200-600 per response

### Tools Available to Agent

1. `Think` - Internal reasoning
2. `Calculator` - Mathematical operations
3. `RAG` - Knowledge base retrieval
4. `criar_paciente` - Sub-workflow for patient creation
5. `get_available` - Sub-workflow for availability check
6. `schedule` - Sub-workflow for appointment booking
7. `escala_humano` - Sub-workflow for human escalation

---

## 02 - Create Patient

**File:** `workflows/02-create-patient.json`

### Purpose
Creates a patient record in the Clinicorp medical system.

### Trigger
- **Type:** Execute Workflow Trigger
- **Called by:** Main Orchestrator

### Input Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `remoteJid` | string | WhatsApp ID of the lead |

### Flow

```
Trigger → Get Lead Info → Check Patient Exists → Create Patient → Update Lead
```

### API Integration

**Clinicorp API Endpoint:**
```
POST https://api.clinicorp.com/rest/v1/patient/create
```

**Required Fields:**
- `subscriber_id` - Clinic identifier
- `Name` - Patient full name
- `BirthDate` - Date of birth
- `Email` - Email address
- `MobilePhone` - Phone number
- `DocumentId` - CPF (Brazilian tax ID)

### Output
Returns `{ status: "success" }` when patient is created successfully.

---

## 03 - Human Escalation

**File:** `workflows/03-human-escalation.json`

### Purpose
Escalates the conversation to a human agent when the AI cannot handle the request.

### Trigger
- **Type:** Execute Workflow Trigger
- **Called by:** Main Orchestrator

### Escalation Triggers
- Partnership inquiries
- Employment questions
- Topics outside clinic services
- Customer explicitly requests human

### Flow

```
Trigger → Get Lead → Update Kommo Status → Return Message
```

### Kommo Integration

Updates the lead pipeline status to indicate human follow-up needed:
- **Pipeline ID:** 10597307
- **Status ID:** 88644147 (Human Escalation)

---

## 04 - Get Availability

**File:** `workflows/04-get-availability.json`

### Purpose
Queries available appointment slots from Clinicorp.

### Trigger
- **Type:** Execute Workflow Trigger
- **Called by:** Main Orchestrator

### Input Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `remoteJid` | string | WhatsApp ID |
| `data` | string | Requested date (YYYY-MM-DD) |
| `periodo` | string | "manhã" or "tarde" |

### Flow

```
Trigger → Get Lead → AI Agent → Format Response
                        ↓
              Clinicorp API (get_available_days)
```

### Filtering Rules

1. **Always exclude:** 12:00 - 13:00 (lunch)
2. **Morning (manhã):** Show times until 11:00
3. **Afternoon (tarde):** Show times from 13:00
4. **No preference:** Show all except lunch

### Response Format

```
📅 *Horários disponíveis para o dia 07/08:*
🕘 09:00
🕚 11:00
🕑 13:00
🕓 16:15

👉 *Responda com o horário que preferir para agendarmos sua consulta.*
```

---

## 05 - Schedule Appointment

**File:** `workflows/05-schedule-appointment.json`

### Purpose
Books a confirmed appointment in Clinicorp and updates CRM records.

### Trigger
- **Type:** Execute Workflow Trigger
- **Called by:** Main Orchestrator

### Input Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `remoteJid` | string | WhatsApp ID |

### Flow

```
Trigger → Get Lead → Format Phone → AI Agent → Update Contacts → Update Leads
                                        ↓
                              Clinicorp (create_appointment)
```

### Business Rules

1. **Date Constraint:** Only dates on/after 2025-09-01
2. **Business Days:** Monday - Friday only
3. **Hours:** 08:00 - 18:00
4. **Duration:** Fixed 1 hour

### Clinicorp API

**Endpoint:**
```
POST https://api.clinicorp.com/rest/v1/appointment/create_appointment_by_api
```

**Required Fields:**
- `Patient_PersonId`
- `PatientName`
- `MobilePhone`
- `Email`
- `fromTime`
- `toTime`
- `date`
- `Clinic_BusinessId`
- `Dentist_PersonId`
- `Procedures`

### Kommo Updates

After successful booking:
1. Updates contact with email and phone
2. Updates lead with "Agendado" (Scheduled) status
3. Adds scheduling tag

---

## Database Schema

### Leads Table (Supabase)

```sql
CREATE TABLE leads (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(255),
    telefone VARCHAR(50),
    remotejid VARCHAR(100) UNIQUE,
    email VARCHAR(255),
    cpf VARCHAR(14),
    data_nascimento DATE,
    tipo_interesse TEXT,
    pipeline_id BIGINT,
    contactId BIGINT,
    patientId BIGINT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### Documents Table (Vector Store)

```sql
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding vector(1536),
    metadata JSONB
);
```

---

## Error Handling

### Common Error Scenarios

1. **Lead not found** - Creates new lead automatically
2. **Patient already exists** - Skips creation, returns success
3. **No availability** - Informs customer and suggests alternatives
4. **API timeout** - Retries up to 3 times
5. **Invalid date** - Adjusts to next valid business day

### Logging

All workflows log to n8n execution history. Critical errors trigger notifications via the main orchestrator.
