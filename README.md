# Topic 8: Integrating Multiple APIs Together (Step-by-Step Practical Blueprint)

**Course:** n8n Full-Stack Enterprise Automation Engineering  
**Module:** Multi-API Orchestration, Correlation Tracing & Ancestor State Mapping  
**Author / Lead Engineer:** Abhishek Nikam (`abhishek.n@tayanasolutions.com`)  
**Target Repository:** `https://github.com/abhisheknikam3/topic-08-integrating-multiple-apis-together`  
**Primary Workflow File:** `Topic_08_Integrating_Multiple_APIs_Together.json`  

---

## 1. Executive Summary & Objective

Enterprise support and operations pipelines rarely live inside a single API. A single customer support event typically requires coordinating state across multiple services:
1. **Support Ticket Ingestion**: Capturing structured ticket metadata (`ticketId`, `customerEmail`, `issueDescription`).
2. **Distributed Correlation ID Generation**: Synthesizing a deterministic timestamped `transactionId` (`TX-yyyyMMddHHmmss-<rand>`) passed via HTTP headers (`X-Correlation-ID`) for end-to-end observability.
3. **Customer Identity Lookup & Pass-Through**: Resolving an email address to an internal database `customerId` (`CUST-7744`) while preserving all upstream payload fields (`includeOtherFields: true`).
4. **Database Record Persistence**: Writing normalized ticket records to a REST database endpoint (`POST https://jsonplaceholder.typicode.com/posts`, HTTP `201 Created`).
5. **Multi-Node Ancestor State Synthesis**: Dispatching a confirmation alert (`POST https://postman-echo.com/post`, HTTP `200 OK`) that combines immediate parent output (`$json.transactionId`) with ancestor node attributes (`$('Initialize Transaction').item.json.customerEmail`).

This project delivers a verified implementation of **Topic 8: Integrating Multiple APIs Together**, tested against live endpoints and exported with complete pre-pinned test data.

---

## 2. System Architecture & Topology

### 2.1 Visual Pipeline Topology

```
┌─────────────────────────────────┐
│         Manual Trigger          │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│     Incoming Support Ticket     │  (Edit Fields / Set: Raw JSON)
│  - ticketId: "TCK-8855"         │
│  - customerEmail                │
│  - issueDescription             │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│      Initialize Transaction     │  (Edit Fields / Set: Manual)
│  - transactionId: TX-...        │  - Passes through ticketId, email, issue
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│    Customer Database Lookup     │  (Edit Fields / Set: Keep Other Fields)
│  - customerId: CUST-7744        │  - Ternary lookup on customerEmail
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│         Log to Database         │  (POST jsonplaceholder.typicode.com/posts)
│  - Header: X-Correlation-ID     │  -> Returns HTTP 201 Created (id: 101)
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│     Send Notification Alert     │  (POST postman-echo.com/post)
│  - Uses Ancestor Lookups        │  -> Returns HTTP 200 OK Echo Confirmation
└─────────────────────────────────┘
```

### 2.2 Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Automation Engineer
    participant Ticket as Incoming Support Ticket
    participant Tx as Initialize Transaction
    participant Lookup as Customer Database Lookup
    participant DB as Mock Database API (jsonplaceholder)
    participant Notify as Notification Service (postman-echo)

    Dev->>Ticket: Trigger workflow with TCK-8855
    Ticket->>Tx: Pass ticket metadata
    Tx->>Lookup: Generate TX-20261127162614-456
    Lookup->>DB: Resolve CUST-7744 & POST /posts [X-Correlation-ID: TX-...]
    DB-->>Lookup: HTTP 201 Created {"id": 101, "status": "LOGGED", ...}
    Note over Notify: Combine $('Initialize Transaction').item.json<br/>with $json.transactionId
    DB->>Notify: POST /post {"alertType": "EMAIL", "recipient": "alice@example.com", ...}
    Notify-->>Dev: HTTP 200 OK Confirmation Echo
```

---

## 3. Step-by-Step Implementation Guide

### Step 1: Initialize Support Ticket Metadata
1. Add a **Manual Trigger** node and connect an **Edit Fields (Set)** node named **`Incoming Support Ticket`**.
2. Set **Mode** to `Raw (Using JSON)` and paste:
```json
{
  "ticketId": "TCK-8855",
  "customerEmail": "alice@example.com",
  "issueDescription": "My account password reset button is not working."
}
```
3. Click **Test step** to populate the ticket payload.

---

### Step 2: Generate Unique Transaction ID
1. Connect an **Edit Fields (Set)** node named **`Initialize Transaction`**.
2. Add string fields:
   - `transactionId`: `{{ 'TX-' + $now.toFormat('yyyyMMddHHmmss') + '-' + Math.floor(Math.random()*1000) }}`
   - `ticketId`: `{{ $json.ticketId }}`
   - `customerEmail`: `{{ $json.customerEmail }}`
   - `issueDescription`: `{{ $json.issueDescription }}`
3. Click **Test step** to verify a unique correlation ID is generated.

---

### Step 3: Resolve Customer ID via Lookup Logic
1. Connect an **Edit Fields (Set)** node named **`Customer Database Lookup`**.
2. Toggle **Include Other Input Fields** (`Keep Only Set Fields: No`) so `transactionId`, `ticketId`, and `issueDescription` pass through.
3. Add field `customerId`:
   - `{{ $json.customerEmail === 'alice@example.com' ? 'CUST-7744' : 'CUST-9999' }}`
4. Click **Test step** to confirm `customerId: "CUST-7744"` is appended.

---

### Step 4: Log Ticket Details to a Mock Database API
1. Connect an **HTTP Request** node named **`Log to Database`**.
2. Configure:
   - **Method:** `POST`
   - **URL:** `https://jsonplaceholder.typicode.com/posts`
   - **Headers:** `X-Correlation-ID` = `{{ $json.transactionId }}`
   - **JSON Body:**
```json
{
  "transactionId": "{{ $json.transactionId }}",
  "customerId": "{{ $json.customerId }}",
  "ticketId": "{{ $json.ticketId }}",
  "details": "{{ $json.issueDescription }}",
  "status": "LOGGED"
}
```
3. Click **Test step** and verify `201 Created`.

---

### Step 5: Send Confirmation Alert using Ancestor Variables
1. Connect an **HTTP Request** node named **`Send Notification Alert`**.
2. Configure:
   - **Method:** `POST`
   - **URL:** `https://postman-echo.com/post`
   - **JSON Body:**
```json
{
  "alertType": "EMAIL",
  "recipient": "{{ $('Initialize Transaction').item.json.customerEmail }}",
  "subject": "Support Ticket {{ $('Initialize Transaction').item.json.ticketId }} Logged",
  "body": "Hi, your ticket has been successfully registered under Transaction ID {{ $json.transactionId }}. We will investigate shortly."
}
```
3. Click **Test step** and confirm the echoed email confirmation payload.

---

### Step 6: Save and Execute the Orchestration Workflow
1. Rename the workflow to **`N8N API Orchestration Workflow`**.
2. Click **Save** and execute **Test workflow** — all 5 operational nodes complete with green checkmarks.

---

## 4. Data Lineage & Correlation Matrix

| Field | Origin Node | Resolution Expression | Example Value |
| :--- | :--- | :--- | :--- |
| `ticketId` | `Incoming Support Ticket` | `$('Initialize Transaction').item.json.ticketId` | `"TCK-8855"` |
| `customerEmail` | `Incoming Support Ticket` | `$('Initialize Transaction').item.json.customerEmail` | `"alice@example.com"` |
| `transactionId` | `Initialize Transaction` | `'TX-' + $now.toFormat('yyyyMMddHHmmss') + '-' + Math.floor(Math.random()*1000)` | `"TX-20261127162614-456"` |
| `customerId` | `Customer Database Lookup` | `$json.customerEmail === 'alice@example.com' ? 'CUST-7744' : 'CUST-9999'` | `"CUST-7744"` |
| `X-Correlation-ID` | `Log to Database` | `{{ $json.transactionId }}` | `"TX-20261127162614-456"` |

---

## 5. Verification & Test Telemetry

`Topic_08_Integrating_Multiple_APIs_Together.json` includes complete **pre-pinned test data** (`pinData`) across all 5 nodes for immediate offline inspection.

---

## 6. LMS Assessor Submission Details

- **Student Name:** Abhishek Nikam
- **Email:** `abhishek.n@tayanasolutions.com`
- **Course Module:** Topic 8: Integrating Multiple APIs Together
- **GitHub Repository:** `https://github.com/abhisheknikam3/topic-08-integrating-multiple-apis-together`
- **Workflow JSON File:** `Topic_08_Integrating_Multiple_APIs_Together.json`
- **Documentation Guide:** `README.md` & `README.pdf`
