# Security, Secret Management, and Guardrails for AI Workflows / Seguridad, Gestión de Secretos y Guardrails para Flujos de IA

**Author / Autor:** Melchor Armando Morales García  
**Context / Contexto:** Production n8n deployments and LLM-powered automation / Despliegues productivos de n8n y automatización con LLM  
**Focus / Enfoque:** Least privilege, prompt-injection defense, and human-in-the-loop safety / Mínimo privilegio, defensa ante *prompt injection* y control humano

---

## Secret Management / Gestión de secretos

- **EN / ES:** Store API keys, webhook URLs, and encryption keys exclusively in local `.env` files or n8n encrypted credentials—never inside exported workflow JSON files. / Guarda API keys, URLs de *webhook* y claves de cifrado solo en `.env` local o credenciales cifradas de n8n; nunca en JSON exportados.
- **EN / ES:** Commit only `.env.example` with placeholder values to version control. / Sube al repositorio únicamente `.env.example` con valores de ejemplo.
- **EN / ES:** Rotate credentials immediately if a workflow export or log snippet exposes sensitive tokens. / Rota credenciales de inmediato si un JSON o *log* expone *tokens*.

## Input Validation & Prompt-Injection Mitigation / Validación de entrada y mitigación de *prompt injection*

- **EN / ES:** Sanitize and enforce size limits on all incoming webhook payloads before sending text to an LLM. / Sanea y limita el tamaño de los *payloads* entrantes antes de enviarlos al modelo.
- **EN / ES:** Separate **system instructions** from **untrusted user/alert content** to reduce instruction-override risks. / Separa las **instrucciones del sistema** del **contenido no confiable** para reducir suplantaciones.
- **EN / ES:** Require strict structured outputs (JSON schemas) when downstream nodes perform automated actions. / Exige salidas estructuradas (esquemas JSON) cuando los nodos siguientes ejecutan acciones.

## Human-in-the-Loop Controls / Controles *Human-in-the-Loop*

- **EN / ES:** Read-only actions (alert enrichment, summarization, runbook lookup) may run automatically. / Las acciones de solo lectura (enriquecimiento, resumen, consulta de *runbooks*) pueden ejecutarse en automático.
- **EN / ES:** State-changing production actions (service restarts, firewall updates, database writes) must require explicit human approval before execution. / Cambios de estado en producción (reinicios, *firewall*, escrituras en BD) deben exigir aprobación humana explícita.
- **EN / ES:** Maintain execution logs and audit trails for every automated recommendation and operator override. / Mantén registros de ejecución y auditoría para cada recomendación automática o intervención manual.
