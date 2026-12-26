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

## Security & version notes (December 2026)

- **CVE-2026-77231 (CVSS 7.1, cross-tenant job streaming):** Fixed in Camunda **8.10.11** (affects multi-tenant 8.10 clusters using job streaming; 8.9 and earlier are not affected — see [DataForge summary of Notice 86](https://www.dataforge.co.nz/insights/camunda-8-s-tenant-flaw-why-8-10-11-isn-t-enough-for-nz-teams/)). For Self-Managed 8.10 installations, treat **8.10.13** or newer as the minimum baseline to cover subsequent security notices as well. This local Docker Compose lab runs single-tenant for learning purposes only.
- **AI Agent element templates:** Camunda 8.10 (October 2026) deprecated legacy AI Agent element templates in favor of new native, provider-decoupled templates requiring manual per-element migration ([Camunda 8.10 Release Announcements](https://docs.camunda.io/docs/reference/announcements-release-notes/8100/8100-announcements/), [What's new in 8.10](https://docs.camunda.io/docs/reference/announcements-release-notes/8100/whats-new-in-810/)). Camunda 8.11 alpha (November/December 2026) further introduces document-by-reference handling (`fromAi` document parameters and `responseDocuments`, [Camunda 8.11 Release Notes](https://docs.camunda.io/docs/next/reference/announcements-release-notes/8110/8110-release-notes/)).

## Author

Marián Ščípa — [marianscipa.me](https://marianscipa.me) · [LinkedIn](https://www.linkedin.com/in/marianscipa)
