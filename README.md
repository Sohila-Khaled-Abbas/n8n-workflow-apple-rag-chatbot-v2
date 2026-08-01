<div align="center">

# ⚡ Apple Products Technical Support RAG AI Agent (V2)

**Category:** `RAG & Knowledge Bases`  
*Retrieval-Augmented Generation (RAG) assistant indexing Apple technical support documentation for context-aware Q&A.*

![n8n](https://img.shields.io/badge/n8n-informational?style=flat-square) ![Qdrant Vector DB](https://img.shields.io/badge/Qdrant_Vector_DB-informational?style=flat-square) ![OpenAI Embeddings](https://img.shields.io/badge/OpenAI_Embeddings-informational?style=flat-square) ![LangChain Conversational Agent](https://img.shields.io/badge/LangChain_Conversational_Agent-informational?style=flat-square) ![Chat Trigger](https://img.shields.io/badge/Chat_Trigger-informational?style=flat-square)
[![n8n Compatible](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=flat-square&logo=n8n&logoColor=white)](https://n8n.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
[![CI Validation](https://github.com/Sohila-Khaled-Abbas/n8n-workflow-apple-rag-chatbot-v2/actions/workflows/validate-workflow.yml/badge.svg)](https://github.com/Sohila-Khaled-Abbas/n8n-workflow-apple-rag-chatbot-v2/actions)

[Main Portfolio Hub](https://github.com/Sohila-Khaled-Abbas/n8n-production-queue-setup) · [Architecture & Principles](#-software-engineering-architecture--standards) · [How to Import](#-how-to-import-and-run)

</div>

---

## 💡 Business Case & Value

Eliminates AI hallucinations by grounding responses strictly in verified product documentation with source citation.

---

## 🏗️ Software Engineering Architecture & Standards

This repository adheres to strict software engineering standards to guarantee reliability, maintainability, and clean decoupling:

### 1. Architectural Decoupling & Boundaries
- **Single Responsibility Principle:** Each node or sub-workflow handles a distinct responsibility (Trigger parsing, AI logic, DB persistence, or Notification dispatch).
- **Loose Coupling:** Inter-node communication relies on structured JSON contracts. Data transformations are encapsulated inside dedicated Code nodes.

### 2. Resilience & Error Handling
- **Idempotent Operations:** State modifications in persistent databases (PostgreSQL, MSSQL, Google Sheets) use upsert keys to prevent duplicate records on retries.
- **Graceful Degradation & Retries:** External API connections feature automatic retry conditions (e.g. 503 cold start protections, HTTP timeout configurations).

### 3. Security & Zero-Trust Secrets
- **No Hardcoded Credentials:** All API keys, bot tokens, and database passwords are isolate via n8n Credential Stores and `.env` environment variables.

---

## 📐 System Architecture & Data Flow

```mermaid
graph LR
    UserMsg[User Technical Question] --> Embed[OpenAI Embedding Generator]
    Embed --> Qdrant[Qdrant Vector DB Similarity Search]
    Qdrant --> Context[Retrieve Top Relevant Doc Snippets]
    Context --> Agent[LangChain RAG Agent]
    Agent --> Response[Answer with Source Citations]
```

---

## 🛠️ Tech Stack & Integration Details

- **Workflow Engine:** n8n Automation Stack
- **Active Integrations:** n8n, Qdrant Vector DB, OpenAI Embeddings, LangChain Conversational Agent, Chat Trigger
- **Total Nodes:** `23`
- **Node Breakdown:** `googleDrive`, `documentDefaultDataLoader`, `stickyNote`, `agent`, `toolVectorStore`, `chatTrigger`, `googleDriveTrigger`, `manualTrigger`, `splitInBatches`, `textSplitterRecursiveCharacterTextSplitter`, `set`, `vectorStoreQdrant`, `embeddingsOllama`, `memoryPostgresChat`, `lmOllama`, `lmChatOllama`, `timeSaved`
- **Trigger Mechanisms:** `When chat message received`, `Google Drive Trigger`, `When clicking ‘Execute workflow’`
- **Topics & Tags:** `#n8n` `#n8n-workflow` `#rag` `#qdrant` `#openai-embeddings` `#vector-database` `#ai-agent` `#software-engineering`

---

## 🧪 Quality Assurance & CI/CD

This repository includes an automated **GitHub Actions CI/CD Pipeline** ([`validate-workflow.yml`](.github/workflows/validate-workflow.yml)) that validates `workflow.json` on every commit:
- ✅ **JSON Schema Linting:** Verifies valid JSON syntax and root structure.
- ✅ **Node Contract Audit:** Ensures node parameters and connections are unbroken.
- ✅ **Secret Scanning Guard:** Verifies no unencrypted API keys exist in plain text.

---

## 🚀 How to Import and Run

To import this workflow into your n8n instance:

1. **Download Workflow JSON:**
   Download the [`workflow.json`](workflow.json) file from this repository.

2. **Import into n8n:**
   - Open your n8n Editor UI.
   - Click on **Workflow Menu** -> **Import from File...** (or copy raw JSON content and paste directly into canvas with `Ctrl + V` / `Cmd + V`).

3. **Configure Credentials:**
   - Provision required API credentials in n8n for (n8n, Qdrant Vector DB, OpenAI Embeddings).

4. **Activate & Test:**
   - Toggle the workflow switch to **Active** and test execution.

---

## 🔗 Related Portfolio Workflows

This workflow is part of the **Production n8n Workflow Portfolio**. Explore more production-grade workflows in the main hub:  
👉 **[https://github.com/Sohila-Khaled-Abbas/n8n-production-queue-setup](https://github.com/Sohila-Khaled-Abbas/n8n-production-queue-setup)**

---

## 📄 License
Released under the [MIT License](LICENSE).
