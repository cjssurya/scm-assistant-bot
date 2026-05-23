# SCM Assistant Bot

A Retrieval-Augmented Generation (RAG) chatbot built using Flowise Cloud for answering Supply Chain Management (SCM) questions from supplier performance datasets and governance policy documents.

---

# Public Chatbot URL

```txt
https://cloud.flowiseai.com/chatbot/[your-chatbot-id]
```

Replace with your actual chatbot URL.

---

# Project Overview

This project was developed as part of the Trinamix Inc Junior AI Engineer Hiring Task.

The chatbot answers supplier governance and procurement-related questions using:

- Supplier Performance CSV dataset
- Governance Policy PDF
- Flowise Cloud RAG Pipeline
- Groq LLM
- HuggingFace Embeddings

---

# Technologies Used

| Component | Technology |
|---|---|
| Framework | Flowise Cloud |
| LLM | Groq - llama-3.3-70b-versatile |
| Embeddings | HuggingFace BAAI/bge-small-en-v1.5 |
| Retrieval | Document Store Retriever |
| Chain | Conversational Retrieval QA Chain |
| Data Sources | CSV + PDF |

---

# Files Used

| File | Purpose |
|---|---|
| supplier_performance_data.csv | Supplier metrics and procurement records |
| SupplyChain_Governance_Policy_v3.2.pdf | Governance rules and supplier policies |
| scm_assistant.json | Exported Flowise chatflow |

---

# Flowise Setup Process

## 1. Create Flowise Account

- Open https://flowiseai.com
- Create free account
- Login to dashboard

---

## 2. Create Document Store

Created document store:

```txt
SCM_Document_Store
```

Uploaded:
- Governance PDF
- Supplier CSV

Configured:
- Recursive Character Text Splitter
- HuggingFace Embeddings

---

# Chunk Configurations Tried

## Configuration A

| Setting | Value |
|---|---|
| Chunk Size | 1000 |
| Chunk Overlap | 200 |

### Results

| File | Chunks |
|---|---|
| PDF | 19 |
| CSV | 2000 |

---

## Configuration B

| Setting | Value |
|---|---|
| Chunk Size | 500 |
| Chunk Overlap | 100 |

### Results

| File | Chunks |
|---|---|
| PDF | 35 |
| CSV | 4000 |

---

# Screenshots Included

Inside `/screenshots`

- 1_dashboard.png
- 2_docstore_created.png
- 3_pdf_loader.png
- 4_csv_file.png
- 5_configA.png
- 6_pd-loader.png
- 7_configB.png
- 8_chatflow_canvas.png

---

# Chatflow Architecture

The Flowise pipeline contains:

1. Groq Chat Model
2. Document Store Retriever
3. Conversational Retrieval QA Chain

Workflow:

```txt
User Query
   ↓
Retriever
   ↓
Relevant Chunks
   ↓
Groq LLM
   ↓
Final Response
```

---

# Prompt Engineering

## Rephrase Prompt

```txt
You are SCM Assistant for BQBYTE Technologies.
Answer questions using the supplier performance
data and governance policy provided.
Cite policy sections when referencing rules.
Be precise with supplier names and numbers.
```

## Response Behavior

- Only answers from provided documents
- Avoids hallucinations
- Refuses unrelated questions
- Maintains assistant role consistency

---

# Sample Questions & Answers

---

## Q1. Which Tier-3 suppliers have an active disruption flag, and what response level applies per policy?

### Answer

11 Tier-3 suppliers:

- Dravex Components India
- Plataforma Metales SA
- Maghreb Castworks
- Helios Pack Greece
- Cerromax Mineria
- Orinoco Pack SAPI
- Quetzal Textiles
- Sibertek Molding
- Archipelago PCB Corp
- Varna Electronics EAD
- Deltaforge Vietnam

All are High Risk with an active flag → Level 3 Activate per Policy §9 (CPO escalation + alternate supplier at minimum 40% volume).

---

## Q2. Which suppliers qualify for the annual Volume Rebate Program and how many are there?

### Answer

19 suppliers qualify:

- Borealis Composites
- Crestline Chemical Supply
- Fenwick Alloy Solutions
- Hanguk Circuit Works
- Hokkaido Alloy Tech
- Krauss-Polymex GmbH
- Lakeshore Components
- Lumivex Semiconductor NL
- Maplewood Polymer Corp
- Norbec Alloy Works
- Nordloom Finland Oy
- Orrentek Precision Mfg
- Ostwind Composites AG
- PrecisionForge Taiyuan
- Solveig Eco Packaging
- Straits Packaging Hub
- Tasman Circuit Boards
- Toreval Electronics
- Valdoro Special Alloys

Criteria (Policy §4.2):

- Tier-1
- OTD ≥ 93%
- Defect < 0.5%
- Sustainability Score ≥ 85

---

## Q3. Which region has the highest total PO value, and does it breach the concentration limit?

### Answer

EMEA at $193,987,179.91 — approximately 48.5% of total spend ($399,563,494.10).

This breaches the 45% regional concentration cap (Policy §5.3), requiring a Diversification Plan within 60 days.

---

## Q4. Which suppliers are on Supplier Watch List (SWL) status and what does it restrict?

### Answer

11 suppliers (Compliance Score < 60):

- Deltaforge Vietnam
- Maghreb Castworks
- Helios Pack Greece
- Cerromax Mineria
- Orinoco Pack SAPI
- Varna Electronics EAD
- Quetzal Textiles
- Plataforma Metales SA
- Archipelago PCB Corp
- Dravex Components India
- Sibertek Molding

SWL restricts new PO issuance to 20% of prior quarter volume (Policy §3.4).

---

## Q5. Which product category has the highest average defect rate and does it exceed the Tier-2 limit?

### Answer

Mechanical Components — average 2.12% across 360 POs.

Below the Tier-2 ceiling of 2.50% (Policy §3.2), so no breach — but approaching the limit.

---

# Repository Structure

```txt
scm-assistant-bot/
│
├── README.md
├── scm_assistant.json
├── .gitignore
└── screenshots/
    ├── 1_dashboard.png
    ├── 2_docstore_created.png
    ├── 3_pdf_loader.png
    ├── 4_csv_file.png
    ├── 5_configA.png
    ├── 6_pd-loader.png
    ├── 7_configB.png
    └── 8_chatflow_canvas.png
```

---

# .gitignore

```gitignore
.env
*.env
api_keys.txt
credentials.json
```

---

# Future Improvements

If given more time, the following improvements can be added:

- Hybrid Search (BM25 + Vector Search)
- Metadata Filtering
- Source Citations in Chat Responses
- Memory-based Conversations
- Better Prompt Optimization
- Dashboard Analytics
- Multi-document Query Routing
- Advanced Reranking
- Streaming UI Enhancements

---

# Submission Contents

Repository includes:

- README.md
- scm_assistant.json
- screenshots/
- .gitignore

---

# Exported Chatflow

Included file:

```txt
scm_assistant.json
```

---

# Author

CJS SURYA  
B.Tech Information Technology
