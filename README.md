# Camunda 8 + Local AI Agent Lab

A hands-on **local learning lab** (not a production deployment) exploring **Camunda 8.10.13 Self-Managed** on Linux ARM via Docker Compose — combining deterministic BPMN/DMN process orchestration with a local LLM agent (**Ollama**, `qwen2.5:3b`) and human-in-the-loop task approval.

## Why I built this

Process orchestration platforms are a practical bridge between deterministic business rules (compliance, approvals, audit trails) and probabilistic AI agents. Instead of reading documentation in theory, I deployed the full stack locally, modeled an end-to-end approval process, connected external REST/SMTP services, and wired a local LLM into Camunda's AI Agent subprocess — documenting every real friction point along the way.

## What is inside

```text
camunda-8-ai-agent-lab/
├── bpmn/
│   ├── ai-agent-chat-ollama.bpmn       # Initial blueprint adapted for local Ollama
│   └── ai-agent-chat-ollama-v2.bpmn    # Working v2 with direct provider inputs for 8.10
├── templates/
│   └── ai-agent-subprocess.v2.json     # Camunda AI Agent subprocess connector template
└── docs/
    ├── Camunda_8_study_guide.md        # Step-by-step setup, modeling & troubleshooting notes
    └── Camunda_8_case_study.pdf        # Illustrated walkthrough with screenshots & lessons learned
```

## Two workflows built in the lab

### 1. Deterministic approval flow (BPMN + DMN + Connectors)
- **Trigger:** Web form (`meno`, `suma`, `popis`)
- **Decision (DMN, Unique hit policy):**
  - `< 500` -> automatic completion
  - `500..5000` -> Team Lead human review task
  - `> 5000` -> Director human review task
- **Integrations:** Outbound REST connector (`httpbin.org`) + SMTP Email connector routed to local **Mailpit** for verification.

### 2. AI Agent subprocess with local Ollama
- Runs `ollama/ollama` (`qwen2.5:3b`) in the same Docker network (`camunda-platform`) with zero cloud API keys or token cost.
- Connects Camunda's AI Agent subprocess via OpenAI-compatible custom endpoint (`http://ollama:11434/v1`) and Tasklist form input (`inputText`).
- Captures real-world local pitfalls: template version mismatch (8.11 Hub templates vs. 8.10 runtime), ARM Docker Compose setup, and CPU inference timeout handling (`PT15M`).

## Scope & transparency

- **Environment:** Camunda 8.10.13 Self-Managed, Docker Compose (`docker-compose-full.yaml`), ARM Linux (Debian 12), Ollama (`qwen2.5:3b`).
- **Status:** Personal hands-on learning lab for architecture and delivery exploration — not a production hardened setup (production requires Kubernetes/Helm, managed identity/secrets, CI/CD versioned deployments, monitoring, and commercial licensing).

## Author

Marián Ščípa — [marianscipa.me](https://marianscipa.me) · [LinkedIn](https://www.linkedin.com/in/marianscipa)
