# Camunda 8 hands-on study guide

Camunda 8.10.13 Self-Managed, Docker Compose, ARM Chromebook (Debian 12). Local learning lab, not production experience. Login for all UIs: demo / demo. Screenshots are in the `img/` folder.

## 1. What I built
Approval process: Start "Žiadosť prijatá" -> Business rule task "Určiť schvaľovateľa" (DMN) -> Exclusive gateway "Treba schváliť?" -> User task "Skontrolovať žiadosť" (form) -> Email connector "Poslať notifikáciu" -> End.

| Input | Decision | Result |
|---|---|---|
| Peter, 300 | automaticky | completes automatically |
| Jana, 1500 | vedúci tímu | human task, then email |
| Eva, 8000 | riaditeľ | human task, then email |

Both human tasks were completed and Mailpit received the notifications (`img/mail_done.png`).

## 2. Addresses
- Hub (modeler, environments): http://localhost:8070
- Operate: http://localhost:8080/operate
- Tasklist: http://localhost:8080/tasklist
- Mailpit: http://localhost:8075
- Identity: http://localhost:8084 , Optimize: http://localhost:8083

## 3. Setup commands
```bash
uname -m ; free -h ; df -h /
sudo apt update
sudo apt install -y docker.io docker-compose unzip curl
sudo usermod -aG docker $USER

mkdir -p ~/.docker/cli-plugins
curl -SL https://github.com/docker/compose/releases/download/v2.29.7/docker-compose-linux-aarch64 \
  -o ~/.docker/cli-plugins/docker-compose
chmod +x ~/.docker/cli-plugins/docker-compose
docker compose version

newgrp docker
docker run --rm hello-world

cd ~
curl -LO https://github.com/camunda/camunda-distributions/releases/download/docker-compose-8.10/docker-compose-8.10.zip
unzip docker-compose-8.10.zip -d camunda
cd ~/camunda
docker compose up -d        # lightweight stack
```
Why Docker: Camunda 8 Run has no Linux ARM build, the Docker images do. Compose needs Docker 20.10.16+ and Compose 2.24+.

## 4. Daily commands (run in ~/camunda)
```bash
docker compose -f docker-compose-full.yaml up -d      # start everything incl. Hub
docker compose -f docker-compose-full.yaml ps
docker compose -f docker-compose-full.yaml logs orchestration --tail 40
docker compose -f docker-compose-full.yaml down       # stop, keeps data
docker compose -f docker-compose-full.yaml down -v    # stop and delete volumes

docker compose up -d ; docker compose down            # lightweight stack

# reset stale Operate/Tasklist after switching stacks
docker compose -f docker-compose-full.yaml down
sudo rm -rf camunda-data/h2db*
docker compose -f docker-compose-full.yaml up -d

docker ps --format "table {{.Names}}\t{{.Ports}}"
curl -s "localhost:9200/_cat/indices?v"
docker inspect connectors mailpit --format '{{.Name}}: {{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
docker system df
```
Compose files: `docker-compose.yaml` (cluster + connectors), `docker-compose-hub.yaml` (Hub only, cannot deploy), `docker-compose-full.yaml` (everything, Deploy and run works).

REST API on the lightweight stack only (basic auth):
```bash
curl -u demo:demo -F "resources=@tests/resources/single_user_task.bpmn" http://localhost:8080/v2/deployments
curl -u demo:demo -H "Content-Type: application/json" \
  -d '{"processDefinitionId":"Process_10n6flz"}' http://localhost:8080/v2/process-instances
```

## 5. Modeling cheat sheet
- Form "Žiadosť" (ID `Form_1psi70s`): fields meno (text), suma (number), popis (text area). Set label and Key in General, not Custom properties. The user task references the form ID.
- DMN "Určenie schvaľovateľa" (decision ID `urcenie_schvalovatela`), hit policy Unique: `< 500` -> "automaticky"; `[500..5000]` -> "vedúci tímu"; `> 5000` -> "riaditeľ".
- Business rule task: Called decision `urcenie_schvalovatela`, result variable `schvalovatel`.
- Gateway conditions:
```
= schvalovatel != "automaticky"   (to human task)
= schvalovatel = "automaticky"    (to end)
```
- REST connector (Send REST Request via Browse all): POST https://httpbin.org/post, payload `= {"meno": meno, "suma": suma, "popis": popis}`, result variable `odpoved`.
- Email connector: SMTP host `mailpit`, port 1025, no auth, From proces@test.local, subject `= "Nová žiadosť: " + meno`, body `= "Žiadosť od " + meno + " na sumu " + string(suma) + " EUR: " + popis`.
- Deploy and run: deploy all project resources (process, form, DMN) to environment `camunda-platform`. Test variables:
```json
{"meno": "Jana", "suma": 1500, "popis": "Nový notebook"}
```

## 5b. AI agent with a local model (Ollama)
Blueprint: AI Agent Chat Quick Start (Camunda Marketplace). Model runs as a container in the Camunda network.
```bash
docker run -d --name ollama --network camunda-platform -v ollama:/root/.ollama ollama/ollama
docker exec -it ollama ollama pull qwen2.5:3b
docker exec -it ollama ollama run qwen2.5:3b "Say hello in one short sentence."
docker logs ollama --tail 25
docker logs connectors 2>&1 | grep -i agent | head
docker stop ollama      # before compose down
docker start ollama
```
AI Agent inputs: provider `openai`, backend `custom`, API `completions`, endpoint `http://ollama:11434/v1`, model `qwen2.5:3b`, auth `none`. Start the process from Tasklist (form sets `inputText`), not from Deploy and run.

Findings: Hub offered only 8.11 templates, so the blueprint BPMN was edited directly (provider inputs, template link removed). Validation error "user prompt must not be blank" = process started without the form. Follow-up round failed with "Stream failed" after about 2 min 50 s per CPU model call, likely a timeout (not verified); option: set `provider.openai.timeouts.timeout` to `PT15M`.

Screenshots: `img/agent_tasklist.png`, `img/agent_operate.png`, `img/agent_incident.png`.

## 6. Troubleshooting
| Problem | Cause | Fix |
|---|---|---|
| SaaS sign-up paused | Closed on vendor side | Local Self-Managed setup, retry later |
| Linux error 62 NEED_UPDATE | Outdated ChromeOS | Update ChromeOS, restart |
| No Camunda 8 Run | No Linux ARM build | Docker Compose |
| docker-compose-v2 not found | Not in Debian 12 | Install Compose v2 plugin manually |
| Docker permission denied | Group not loaded | `newgrp docker` |
| Hub: Runtime not connected | Hub-only file has no cluster | Use docker-compose-full.yaml |
| Field key wrong | Typed into Custom properties | Use Key in General |
| Condition `= <1000` invalid | Variable name missing | `= suma <= 1000` |
| Incident: form not found | Form not deployed | Deploy all resources |
| Empty Operate/Tasklist | Stale H2 position from earlier stack | Reset H2 (section 4) |
| API 401 on full stack | Keycloak, not basic auth | Use UIs or a token |
| AI Agent: template not found | Hub offers only 8.11 templates | Edit BPMN provider inputs directly |
| AI Agent: prompt must not be blank | Started without the start form | Start from Tasklist |
| AI Agent: Stream failed | CPU model call about 2 min 50 s, likely timeout | Raise timeout or use a faster model |
| Flow splits implicitly warning | Rule task not in the chain | Wire start -> rule task -> gateway |

## 7. Concepts
- BPMN: flow. DMN: decisions as tables. FEEL: expression language. Process instance: one run. User task: human step in Tasklist. Gateway: routing. Connector: prebuilt integration. Incident: error stopping an instance. Environment: deployment target in Hub 8.10.

## 8. Interview pitch
"The Camunda cloud sign-up was paused, so I built my own environment: Camunda 8.10 Self-Managed in Docker on an ARM Chromebook. I modeled an approval process in BPMN with a form, moved the approval rule into a DMN table, connected REST and email connectors, ran three scenarios and fixed real setup problems along the way. It is a learning project, not production work, but it gave me a concrete feel for how process, decision and integration fit together."

Likely questions: BPMN vs DMN; why orchestration instead of Zapier or RPA; what is an incident; how to go to production (Kubernetes/Helm, real auth, managed storage, secrets, CI/CD, monitoring, license); how to show value (cycle time, automation rate, error rate).

## 9. Sources
- https://docs.camunda.io/docs/self-managed/quickstart/developer-quickstart/docker-compose/configuration/
- https://docs.camunda.io/docs/self-managed/quickstart/developer-quickstart/docker-compose/install-start/
- https://docs.camunda.io/docs/self-managed/deployment/docker/
- https://docs.camunda.io/docs/apis-tools/c8ctl/getting-started/
- https://docs.camunda.io/docs/self-managed/components/hub/configuration/properties/
- https://docs.camunda.io/docs/guides/getting-started-agentic-orchestration/
- https://marketplace.camunda.com/listings/ai-agent-chat-quick-start/
- https://docs.camunda.io/docs/reference/announcements-release-notes/8100/whats-new-in-810/
