# Architectural Patterns for Deterministic + Agentic Workflows in n8n / Patrones Arquitectónicos para Flujos Deterministas + Agénticos en n8n

**Author / Autor:** Melchor Armando Morales García  
**Context / Contexto:** AIOps, SRE automation, and hybrid AI orchestration / Automatización SRE y orquestación híbrida de IA  
**Focus / Enfoque:** Reliability, bounded autonomy, and auditable execution / Fiabilidad, autonomía acotada y ejecución auditable

---

## Design Philosophy / Filosofía de diseño

**EN:** Purely autonomous agents introduce unpredictability into production operations. This architecture pairs **deterministic n8n orchestration** (validation, routing, retries, and notifications) with **bounded AI reasoning** (classification, summarization, and grounded Q&A).

**ES:** Los agentes puramente autónomos introducen imprevisibilidad en operaciones productivas. Esta arquitectura combina **orquestación determinista en n8n** (validación, enrutamiento, reintentos y notificaciones) con **razonamiento acotado de IA** (clasificación, resumen y consultas fundamentadas).

## Core Layers / Capas principales

1. **Ingestion & Normalization / Ingesta y normalización:** Webhooks and alert payloads pass through strict schema validation and default-value assignment before touching any LLM. / Los webhooks y *payloads* de alertas pasan por validación estricta de esquema y valores por defecto antes de invocar un LLM.
2. **Deterministic Routing / Enrutamiento determinista:** Severity checks, environment flags, and rate limits stay in explicit conditional nodes rather than inside model prompts. / Severidad, entorno y límites de tasa se resuelven en nodos condicionales explícitos, no dentro del *prompt*.
3. **Grounded AI Execution (RAG) / Ejecución de IA fundamentada (RAG):** Retrieval queries restrict answers to curated runbooks and internal documentation, requiring explicit source references. / Las consultas restringen las respuestas a *runbooks* y documentación validada, exigiendo citas de origen.
4. **Action & Escalation / Acción y escalamiento:** Outputs are structured into JSON before forwarding to ticketing systems, Slack, Telegram, or email. / Las salidas se estructuran en JSON antes de enviarse a tickets, Slack, Telegram o correo.

## Operational Benefits / Beneficios operativos

- **Predictability / Previsibilidad:** Critical routing logic behaves the same way even if the LLM provider experiences latency or degraded output. / El enrutamiento crítico mantiene su comportamiento aun con latencia o degradación del proveedor LLM.
- **Observability / Observabilidad:** Every workflow step leaves an execution trace inside n8n for post-incident review. / Cada paso deja traza de ejecución en n8n para revisiones post-incidente.
- **Portability / Portabilidad:** Workflows are versioned as clean JSON files without hardcoded secrets or environment-specific tokens. / Los flujos se versionan como JSON limpios sin secretos ni *tokens* fijos.
