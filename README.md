# ai-agents-n8n-blueprints

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![AI Agents](https://img.shields.io/badge/AI-Agents%20%26%20RAG-6E56CF?style=for-the-badge&logo=openai&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-Integrations-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

**EN:** Collection of **n8n** automation blueprints, **AI agents**, and **RAG** pipelines designed for IT operations, incident triage, and document assistance with security guardrails.

**ES:** Colección de *blueprints* de automatización con **n8n**, **agentes de IA** y pipelines **RAG** diseñados para operaciones TI, triaje de incidentes y asistencia documental con *guardrails* de seguridad.  

---

## Architecture / Arquitectura

```mermaid
flowchart LR
    T[Webhook / Alert Trigger] --> N[n8n Orchestrator]
    N --> G[Input Validation & Guardrails]
    G --> A[AI Agent Node]
    A <--> M[LLM Provider API]
    A <--> V[(Vector Store / Knowledge Base)]
    A --> O[Action / Notification Router]
    O --> S[Slack / Telegram / Email / Ticket]
