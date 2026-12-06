# Graph Report - user  (2026-12-06)

## Corpus Check
- 130 files · ~95,739 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 31 file(s) not represented in the graph (top: (none) 28, .properties 2, .xml 1)

## Summary
- 1875 nodes · 3762 edges · 138 communities (111 shown, 27 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 184 edges (avg confidence: 0.86)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- triage-contract
- P5 Vuln fixer Maven, PR-only
- P2 Laboratório base no notebook
- test_schemas.py
- PLANO_MESTRE.md
- server.go
- E3 Recomendação ao plantão com feedback
- agent-workflows
- P6 Executor CI nativo atrás do contrato
- triage-contract/.github/workflows/ci.yml
- fix.py
- testing.T
- test_fix.py
- steps
- .github/.github/workflows/ci.yml
- File Structure
- lab-infra/.github/workflows/ci.yml
- Deps
- containers
- yamllint
- Log4jCoreTest.java
- RoleBinding vuln-fixer-executor
- body
- injection_test.go
- agent-step-images/.github/workflows/ci.yml
- agent-workflows/.github/workflows/ci.yml
- P3 Intake e Workflow de 4 passos
- dispatch_test.go
- intake-adapter/.github/workflows/ci.yml
- test_scan.py
- triage-eval/.github/workflows/ci.yml
- n2-adapter
- D-31: Notificação no Slack com CTA "Revisar PR"; human-in-the-loop é o review do PR; o agente nunca faz merge
- maven-settings.yaml
- Design do intake-adapter (P3, G-P3)
- audit_test.go
- publish.py
- Namespace argo
- containers
- parameters
- run-scenarios.sh
- labs.demo:demo-service
- workflowSpec
- containers
- Service influxdb
- Service mlflow
- spec
- container
- test_publish_notify.py
- containers
- PersistentVolumeClaim influxdb
- images
- Service grafana
- spec
- PersistentVolumeClaim grafana
- spec
- spec
- PersistentVolumeClaim mlflow
- spec
- selector
- securityContext
- spec
- securityContext
- securityContext
- steps
- securityContext
- networkpolicy.yaml
- ConfigMap grafana-datasources
- test_adapter.py
- vuln-fix.yaml
- templates
- securityContext
- grafana_test.go
- CLAUDE.md
- Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)
- footprint.sh
- metadata
- metadata
- volumes
- check-model.sh
- volumes
- Run
- E0 Aprovação e governança
- name
- volumes
- jobs
- container
- spec
- Passos
- intake-adapter.yaml
- spec
- securityContext
- templates
- volumeClaimTemplates
- backoff
- RoleBinding intake-adapter
- containers
- Service minio
- Deployment intake-adapter
- spec
- .github
- intake-adapter/main_test.go
- schema
- ports
- spec
- PersistentVolumeClaim minio
- spec
- fake_openai.py
- Service intake-adapter
- initContainers
- securityContext
- ADR-0006: Modelos por rota no gateway: Decision-1.1, Switchyard, NVIDIA NIM e vLLM
- ADR-0007: N2 roda dentro do pod do fix
- ADR-0008: Executor próprio sobre o Argo, P6 descartado, e avaliador definido pela saída do workflow
- ConfigMap intake-flags
- metadata
- ecma
- workspace/AGENTS.md
- architecture/README.md
- github.com/open-eda-labs/intake-adapter

## God Nodes (most connected - your core abstractions)
1. `P5 Vuln fixer Maven, PR-only` - 56 edges
2. `demo-service` - 51 edges
3. `triage-contract` - 42 edges
4. `P3 Intake e Workflow de 4 passos` - 33 edges
5. `Proposta de dependências vulneráveis do demo-service (verificada 2026-11-14 no OSV; aprovada por Rafa)` - 32 edges
6. `P2 Laboratório base no notebook` - 31 edges
7. `P1 Replay offline` - 27 edges
8. `P0 Preparação e baseline` - 26 edges
9. `newEnv()` - 25 edges
10. `Matriz de bumps medida em 2026-11-15: 20 de 20 batem com a proposta (12 verdes, 8 falhas)` - 25 edges

## Surprising Connections (you probably didn't know these)
- `1. Aplicar os manifestos` --references--> `argo`  [INFERRED]
  intake-adapter/docs/g-p3-roteiro.md → intake-adapter/internal/dispatch/argo.go
- `Pré-requisitos` --references--> `argo`  [INFERRED]
  intake-adapter/docs/g-p3-roteiro.md → intake-adapter/internal/dispatch/argo.go
- `Task 12: Manifestos no `lab-infra` (repositório separado)` --references--> `argo`  [INFERRED]
  intake-adapter/docs/superpowers/plans/2026-12-06-intake-adapter.md → intake-adapter/internal/dispatch/argo.go
- `Decisão` --references--> `data`  [INFERRED]
  open-eda-labs.github.io/docs/adr/0009-fechamento-da-poc-escopo-e-definicoes.md → intake-adapter/internal/normalize/grafana.go
- `schemas/recommendation.yaml (saída da triagem e do vuln fixer)` --realizes--> `schemas/recommendation.schema.json`  [INFERRED]
  triage-contract/README.md → open-eda-labs.github.io/docs/PLANO_MESTRE.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Escada de autonomia (D-25): Shadow E2, Recomendar E3, Aprovar E4, Auto-executar E5** — open_eda_labs_github_io_docs_plano_mestre_e2, open_eda_labs_github_io_docs_plano_mestre_e3, open_eda_labs_github_io_docs_plano_mestre_e4, open_eda_labs_github_io_docs_plano_mestre_e5 [EXTRACTED 1.00]
- **Classes de dado D0 a D3 (D-42)** — dataclass_d0, dataclass_d1, dataclass_d2, dataclass_d3 [EXTRACTED 1.00]
- **Caminho mínimo da PoC: P0, P1, P3, P5 (todo no laboratório)** — open_eda_labs_github_io_docs_plano_mestre_p0, open_eda_labs_github_io_docs_plano_mestre_p1, open_eda_labs_github_io_docs_plano_mestre_p3, open_eda_labs_github_io_docs_plano_mestre_p5 [EXTRACTED 1.00]
- **Workflow de triagem de quatro passos** — open_eda_labs_github_io_docs_plano_mestre_workflow_passo_1, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_2, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_3, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_4 [EXTRACTED 1.00]

## Communities (138 total, 27 thin omitted)

### Community 0 - "triage-contract"
Cohesion: 0.08
Nodes (47): D0 operacional, D1 interno, D2 pessoal (LGPD), D3 proibido, N3: sem versão corrigida na mesma linha (backport); fora de P5, docs/allowed-fields.md, D-06: Chamada direta estruturada antes de harness, com coleta determinística de evidência, D-10: Evento: envelope CloudEvents com data próprio; duplicata definida por source + id (+39 more)

### Community 1 - "P5 Vuln fixer Maven, PR-only"
Cohesion: 0.05
Nodes (67): Custo de saída do harness do N2 (G-P5), Troca para OpenHands, Aviso: dependências vulneráveis de propósito; não corrigir fora do pipeline do vuln fixer; ignorar Dependabot e alertas do GitHub, Matriz de bumps medida em 2026-11-15: 20 de 20 batem com a proposta (12 verdes, 8 falhas), Dependência #1: log4j-core (+ log4j-api) 2.14.1 (CVE-2021-44228), Dependência #2: commons-text 1.9 (CVE-2022-42889), Dependência #3: guava 31.1-jre (CVE-2023-2976), Dependência #4: commons-io 2.6 (CVE-2021-29425) (+59 more)

### Community 3 - "P2 Laboratório base no notebook"
Cohesion: 0.08
Nodes (39): Cenários de falha (latência, erro, OOM simulado com teto de 16 MB) em scenarios.yaml e chaos/run-scenarios.sh, demo-service como alvo da injeção de falhas do replay (cenários em chaos/), eval/toolcalling/cases/, eval/toolcalling/report.md, eval/toolcalling/run.py, eval/toolcalling/tools/, lab/argo/values.yaml, lab/k3s/ (+31 more)

### Community 4 - "test_schemas.py"
Cohesion: 0.13
Nodes (17): cases(), load(), replaced(), string_leaves(), test_event_reference_matches_alert_event(), test_every_event_type_closes_data_with_ref(), test_every_invalid_example_has_a_rule(), test_invalid_example_fails_for_the_expected_reason() (+9 more)

### Community 5 - "PLANO_MESTRE.md"
Cohesion: 0.11
Nodes (45): Contradição 1: P0 "Roda na empresa, sem infraestrutura nova" e "conjunto guardado em repositório interno", Contradição 2: Tabelas de etapas põem P0 e P1 na trilha Empresa, dependendo de Q-03, Q-04, Q-14, Contradição 3: G-P0 exige endpoint sancionado e autorização escrita: nunca passa, Contradição 4: P1 pede endpoint sancionado e avaliação cega e dupla; D-38 diz só Rafa, Contradição 5: Arquitetura de referência diz executor condicional (D-18), mas D-18 foi substituída, Contradição 6: "P0 e P1 primeiro; P2 e P3 em paralelo" contra P0 depender de P2, Contradição 7: G-PoC lista quatro condições sem G-P5, que D-37 exige, Contradição 8: Caminho mínimo: princípios P0, P1, P3, P5; tabela sem P5 (+37 more)

### Community 6 - "server.go"
Cohesion: 0.11
Nodes (3): line, alert, engine()

### Community 7 - "E3 Recomendação ao plantão com feedback"
Cohesion: 0.16
Nodes (15): WorkflowEventBinding + WorkflowTemplate alert-triage, D-12: Auditoria append-only desde o dia 1, fora do OTel; tracing reduzido a trace_id propagado, D-33: Publicação em schema próprio e neutro; adapter Slack agora, adapter Teams (Power Automate) depois, E3 Recomendação ao plantão com feedback, G-E3, Q-05: Há baseline de MTTI medido para os tipos-alvo?, Q-12: O canal de saída renderiza links ou imagens? Qual canal o plantão usa?, R-03: Humano manipulado ou induzido por recomendação errada ou injetada (+7 more)

### Community 8 - "agent-workflows"
Cohesion: 0.09
Nodes (23): Contenção do demo-service: escuta só 127.0.0.1; /chaos/* exige JWT HS256 (503 sem segredo); sem entrada HTTP crua em API vulnerável; NetworkPolicy de egress; container sem root, WSL2, Convenção antes de configuração (lint no workflow reutilizável do .github), lab/footprint.md, D-01: Cobrar independência do contrato entre as peças, não do produto que executa, D-08: Três caminhos de consumo de IA: IDE ao gateway, chamada direta, harness headless PR-only, D-23: Laboratório em máquina própria; nuvem paga só pontual, D-24: Separar projeto pessoal e proposta corporativa; dado da empresa não entra no laboratório (+15 more)

### Community 9 - "P6 Executor CI nativo atrás do contrato"
Cohesion: 0.16
Nodes (20): Contradição 13: P5 diz E4 recebe vuln fixer, mas E4 depende de G-P6, docs/executor-comparison.md, drivers/gh-aw/, D-19: Executor de CI nativo é escolhido pelo SCM da empresa, D-25: Escada de autonomia: Shadow, Recomendar, Aprovar, Auto-executar baixo risco, E4 Executor de código com PR/MR e aprovação humana, E5 Escala e auto-execução de baixo risco, Escada de autonomia (Shadow, Recomendar, Aprovar, Auto-executar baixo risco) (+12 more)

### Community 10 - "triage-contract/.github/workflows/ci.yml"
Cohesion: 0.10
Nodes (20): jobs, lint, schemas, uses, name, on, pull_request, push (+12 more)

### Community 11 - "fix.py"
Cohesion: 0.11
Nodes (22): ref(), apply(), count(), culprit(), edit_parent(), fail(), latest_tag(), main() (+14 more)

### Community 12 - "testing.T"
Cohesion: 0.14
Nodes (34): NewDailyCap(), NewSemaphore(), TestDailyCap(), TestDailyCapConcorrente(), TestDailyCapDiaUTC(), TestSemaphore(), TestSemaphoreConcorrente(), TestSemaphoreReleaseSolto() (+26 more)

### Community 13 - "test_fix.py"
Cohesion: 0.08
Nodes (40): units(), ev(), fake_trial(), mk(), trial(), git_repo(), hook(), levels() (+32 more)

### Community 14 - "steps"
Cohesion: 0.08
Nodes (26): permissions, runs-on, steps, timeout-minutes, B, GITHUB_ACTOR, GITHUB_TOKEN, jobs (+18 more)

### Community 16 - ".github/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 18 - "File Structure"
Cohesion: 0.08
Nodes (31): File Structure, Task 11: Imagem, CI, README e roteiro de cluster, Task 12: Manifestos no `lab-infra` (repositório separado), Task 13: Fechamento, Task 1: Esqueleto do módulo e conferência do cliente Argo, Task 2: `internal/contract`: schema, validador e deriva, Task 3: `internal/verify`: HMAC e janela, Task 4: `internal/normalize`: Grafana para `alert-event` (+23 more)

### Community 20 - "lab-infra/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 21 - "Deps"
Cohesion: 0.08
Nodes (16): Global Constraints, intake-adapter Implementation Plan, Review Focus, Task 7: `internal/limits`, Respostas da revisão do construtor, Testes e critérios, Dispatcher, DailyCap (+8 more)

### Community 22 - "containers"
Cohesion: 0.13
Nodes (15): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+7 more)

### Community 23 - "yamllint"
Cohesion: 0.22
Nodes (9): jobs, yamllint, run, uses, with, persist-credentials, runs-on, steps (+1 more)

### Community 24 - "Log4jCoreTest.java"
Cohesion: 0.06
Nodes (15): Como foi medido, Conferência final, Ensaio do N2 (2026-11-18), Fecho, Limites desta medição, Medição do vuln fixer (ADR-0005): última release, parent, lib e service, Reexecução depois da revisão externa (2026-11-17), Resultado por pacote (+7 more)

### Community 26 - "RoleBinding vuln-fixer-executor"
Cohesion: 0.07
Nodes (31): kubernetes.io/service-account.name, ServiceAccount vuln-fixer-executor, Secret vuln-fixer-executor.service-account-token, Role vuln-fixer-executor, RoleBinding vuln-fixer-executor, annotations, name, apiVersion (+23 more)

### Community 27 - "body"
Cohesion: 0.15
Nodes (12): description, label, placeholder, body, attributes, id, type, validations (+4 more)

### Community 28 - "injection_test.go"
Cohesion: 0.09
Nodes (18): failingWriter, shortWriter, Task 10: `cmd/` e testes de rajada e injeção, Fake, New(), auditLines(), newEnv(), TestBurstADR0009() (+10 more)

### Community 29 - "agent-step-images/.github/workflows/ci.yml"
Cohesion: 0.09
Nodes (24): runs-on, steps, timeout-minutes, jobs, image, lint, test, uses (+16 more)

### Community 30 - "agent-workflows/.github/workflows/ci.yml"
Cohesion: 0.09
Nodes (26): B, runs-on, steps, timeout-minutes, jobs, image, lint, test (+18 more)

### Community 31 - "P3 Intake e Workflow de 4 passos"
Cohesion: 0.15
Nodes (25): gRPC entre serviços próprios; HTTP+JSON só nas bordas externas, audit/, intake-adapter/, schemas/alert-event.json, tests/burst/, tests/injection-pt/, D-04: Intake adapter próprio na frente do Argo; nunca expor o Argo Server, D-14: Ferramentas por MCP read-only, revisão fixada por servidor, allowlist por digest (+17 more)

### Community 32 - "dispatch_test.go"
Cohesion: 0.12
Nodes (13): argo, wfClient, ArgoConfig, NewArgo(), newArgo(), TestArgoErros(), TestArgoSubmit(), TestFakeConcorrente() (+5 more)

### Community 33 - "intake-adapter/.github/workflows/ci.yml"
Cohesion: 0.25
Nodes (7): name, on, pull_request, push, permissions, contents, branches

### Community 34 - "test_scan.py"
Cohesion: 0.11
Nodes (19): check_trace(), n2_versions(), recommendation(), validate(), events(), test_check_trace_one_trace_per_round(), test_failed(), test_no_change() (+11 more)

### Community 35 - "triage-eval/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 37 - "D-31: Notificação no Slack com CTA "Revisar PR"; human-in-the-loop é o review do PR; o agente nunca faz merge"
Cohesion: 0.31
Nodes (8): Regras da org (perfil): só dados sintéticos ou públicos; tudo como código; PR com agente sem merge; classes D0-D3; convenção antes de configuração, Lacuna: Quem cria o GitHub App do passo de publicação (D-31) e onde fica a chave, D-02: Fase 1 e degraus Shadow/Recomendar read-only, sem credencial de escrita; exceção: passo de publicação do vuln fixer com token curto de GitHub App só para branch e PR draft no demo-service, D-31: Notificação no Slack com CTA "Revisar PR"; human-in-the-loop é o review do PR; o agente nunca faz merge, D-41: Slack do laboratório por incoming webhook, CTA "Revisar PR" como link em texto; botão com feedback só depois do intake (P3), R-04: Token de escrita ao alcance do executor, GitHub App de curta duração, Slack por incoming webhook

### Community 38 - "maven-settings.yaml"
Cohesion: 0.29
Nodes (6): apiVersion, data, settings.xml, kind, metadata, name

### Community 39 - "Design do intake-adapter (P3, G-P3)"
Cohesion: 0.08
Nodes (22): Abordagens consideradas, Anti-metas, Autenticação, Desenho, Design do intake-adapter (P3, G-P3), Estrutura do repositório, Fica para quem constrói, Fluxo de uma entrega (+14 more)

### Community 40 - "audit_test.go"
Cohesion: 0.17
Nodes (17): main(), run(), Task 8: `internal/audit`, Entry, Log, hashOf(), New(), Open() (+9 more)

### Community 41 - "publish.py"
Cohesion: 0.13
Nodes (13): die(), post(), traceparent(), main(), message(), existing(), git(), open_pr() (+5 more)

### Community 42 - "Namespace argo"
Cohesion: 0.18
Nodes (11): Namespace argo, Namespace lab, pod-security.kubernetes.io/enforce, labels, name, apiVersion, kind, metadata (+3 more)

### Community 43 - "containers"
Cohesion: 0.18
Nodes (11): command, env, image, livenessProbe, name, ports, readinessProbe, resources (+3 more)

### Community 44 - "parameters"
Cohesion: 0.40
Nodes (5): parameters, parameters, name, arguments, inputs

### Community 47 - "workflowSpec"
Cohesion: 0.22
Nodes (9): parameters, serviceAccountName, name, value, workflowSpec, arguments, automountServiceAccountToken, entrypoint (+1 more)

### Community 48 - "containers"
Cohesion: 0.20
Nodes (10): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+2 more)

### Community 49 - "Service influxdb"
Cohesion: 0.20
Nodes (10): Service influxdb, app, port, app, matchLabels, apiVersion, kind, spec (+2 more)

### Community 50 - "Service mlflow"
Cohesion: 0.20
Nodes (10): Service mlflow, app, port, app, matchLabels, apiVersion, kind, spec (+2 more)

### Community 51 - "spec"
Cohesion: 0.40
Nodes (5): serviceAccountName, spec, automountServiceAccountToken, entrypoint, executor

### Community 52 - "container"
Cohesion: 0.18
Nodes (11): command, env, image, volumeMounts, name, value, valueFrom, container (+3 more)

### Community 53 - "test_publish_notify.py"
Cohesion: 0.14
Nodes (23): check_patches(), main(), pr_body(), event_name(), branch_of(), capture(), heads(), sh() (+15 more)

### Community 54 - "containers"
Cohesion: 0.09
Nodes (22): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+14 more)

### Community 55 - "PersistentVolumeClaim influxdb"
Cohesion: 0.22
Nodes (8): PersistentVolumeClaim influxdb, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 56 - "images"
Cohesion: 0.22
Nodes (8): images, digest, name, newTag, replicas, count, name, resources

### Community 57 - "Service grafana"
Cohesion: 0.32
Nodes (8): metadata, Service grafana, name, namespace, metadata, apiVersion, kind, metadata

### Community 58 - "spec"
Cohesion: 0.25
Nodes (8): apiVersion, kind, metadata, spec, Deployment grafana, replicas, strategy, type

### Community 59 - "PersistentVolumeClaim grafana"
Cohesion: 0.25
Nodes (8): PersistentVolumeClaim grafana, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 60 - "spec"
Cohesion: 0.25
Nodes (8): app, labels, template, volumes, metadata, spec, name, persistentVolumeClaim

### Community 61 - "spec"
Cohesion: 0.25
Nodes (7): apiVersion, kind, spec, Deployment mlflow, replicas, strategy, type

### Community 62 - "PersistentVolumeClaim mlflow"
Cohesion: 0.25
Nodes (8): PersistentVolumeClaim mlflow, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 63 - "spec"
Cohesion: 0.25
Nodes (8): app, labels, template, volumes, metadata, spec, name, persistentVolumeClaim

### Community 64 - "selector"
Cohesion: 0.29
Nodes (7): app, port, app, matchLabels, spec, ports, selector

### Community 65 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 66 - "spec"
Cohesion: 0.29
Nodes (7): apiVersion, kind, spec, Deployment influxdb, replicas, strategy, type

### Community 67 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 68 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 69 - "steps"
Cohesion: 0.10
Nodes (19): GITHUB_TOKEN, runs-on, steps, timeout-minutes, jobs, image, name, on (+11 more)

### Community 70 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 71 - "networkpolicy.yaml"
Cohesion: 0.12
Nodes (15): apiVersion, ports, kind, key, operator, metadata, name, namespace (+7 more)

### Community 72 - "ConfigMap grafana-datasources"
Cohesion: 0.33
Nodes (5): apiVersion, data, kind, influxdb.yaml, ConfigMap grafana-datasources

### Community 73 - "test_adapter.py"
Cohesion: 0.14
Nodes (10): adapter(), test_empty_diff(), test_forbidden_diff_is_refused(), test_green_writes_patch_that_applies_on_the_input_repo(), test_prompt_carries_the_log_and_the_agent_gets_no_secret(), test_real_cline_against_fake_model(), test_red_verify_writes_nothing(), test_step_limit_and_timeout_stop_the_harness() (+2 more)

### Community 74 - "vuln-fix.yaml"
Cohesion: 0.40
Nodes (4): apiVersion, kind, metadata, name

### Community 75 - "templates"
Cohesion: 0.29
Nodes (7): templates, arguments, name, template, when, name, steps

### Community 76 - "securityContext"
Cohesion: 0.40
Nodes (5): drop, securityContext, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem

### Community 77 - "grafana_test.go"
Cohesion: 0.25
Nodes (15): FromGrafana(), Alert, observed(), fixture(), one(), opts(), TestBatchRejectedWithoutLeak(), TestCanary() (+7 more)

### Community 78 - "CLAUDE.md"
Cohesion: 0.06
Nodes (40): Perguntas para o Rafa na proposta (8): major bump N2 ou N3; critério do re-scan; família = 1 PR; caso artificial de groupId em property; Jetty como servidor; JDK 21 ou 25; quantas falhas no gate; ordem e base, ADR-0001: Convenção antes de configuração; YAML; gRPC entre serviços próprios, D-45 (a registrar no doc vivo): convenção antes de configuração, YAML, gRPC entre serviços próprios, YAML como formato de configuração, schemas e fixtures (JSON Schema escrito em YAML), ADR-0002: Base do demo-service e regras da medição de P5, Em aberto: o re-scan do PR zera só o advisory alvo ou todos os do pacote? (decidir antes de P5 N1), ADR-0003: Repositório central, página do projeto e memória em grafo, Pendente: pacote e versão do Graphify, diretório do grafo, quem o atualiza (sessão de agente ou CI) (+32 more)

### Community 79 - "Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)"
Cohesion: 0.29
Nodes (6): name, on, workflow_call, permissions, contents, Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)

### Community 80 - "footprint.sh"
Cohesion: 0.50
Nodes (3): bloco(), KUBECONFIG, footprint.sh script

### Community 81 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 82 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 83 - "volumes"
Cohesion: 0.50
Nodes (4): volumes, configMap, name, persistentVolumeClaim

### Community 85 - "volumes"
Cohesion: 0.40
Nodes (5): name, volumes, configMap, emptyDir, name

### Community 86 - "Run"
Cohesion: 0.16
Nodes (12): Result, main(), newFlags(), TestUsageDoesNotLeakSecret(), btoi(), Config, Run(), Sign() (+4 more)

### Community 87 - "E0 Aprovação e governança"
Cohesion: 0.14
Nodes (16): ADR unificado de E0, docs/poc-gate.md, docs/replay-report.md, kill-criteria.md da Fase 2, D-05: Argo Workflows é a camada neutra de triagem, D-09: Contrato de modelo: Chat Completions stateless, tools em JSON Schema, nomes lógicos, sem depender de tool_choice, E0 Aprovação e governança, G-E0 (+8 more)

### Community 88 - "name"
Cohesion: 0.18
Nodes (14): kubernetes.io/service-account.name, ServiceAccount intake-adapter, NetworkPolicy intake-adapter, annotations, name, namespace, apiVersion, kind (+6 more)

### Community 89 - "volumes"
Cohesion: 0.40
Nodes (5): name, configMap, emptyDir, name, volumes

### Community 90 - "jobs"
Cohesion: 0.18
Nodes (13): runs-on, steps, jobs, image, lint, test, uses, run (+5 more)

### Community 92 - "container"
Cohesion: 0.22
Nodes (9): command, env, image, securityContext, volumeMounts, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem (+1 more)

### Community 93 - "spec"
Cohesion: 0.25
Nodes (8): metadata, name, requests, accessModes, resources, metadata, spec, volumeClaimTemplates

### Community 94 - "Passos"
Cohesion: 0.17
Nodes (11): 1. Aplicar os manifestos, 2. Um webhook assinado, depois o Grafana, 3. Rajada dentro do cluster, 4. Comparar o cliente, a auditoria e o Argo, 5. Derrubar uma réplica do argo-server durante a rajada, 6. Modo síncrono e `--event-async-dispatch`, A confirmar no cluster, Passos (+3 more)

### Community 95 - "intake-adapter.yaml"
Cohesion: 0.17
Nodes (11): Secret intake-adapter-argo-token, Role intake-adapter, apiVersion, kind, rules, apiGroups, resources, verbs (+3 more)

### Community 96 - "spec"
Cohesion: 0.29
Nodes (6): apiVersion, kind, spec, concurrencyPolicy, schedule, timezone

### Community 97 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 98 - "templates"
Cohesion: 0.33
Nodes (6): tasks, parameters, dag, name, outputs, templates

### Community 100 - "volumeClaimTemplates"
Cohesion: 0.29
Nodes (7): storage, requests, accessModes, resources, volumeClaimTemplates, metadata, spec

### Community 101 - "backoff"
Cohesion: 0.40
Nodes (5): duration, factor, backoff, limit, retryStrategy

### Community 102 - "RoleBinding intake-adapter"
Cohesion: 0.17
Nodes (12): RoleBinding intake-adapter, apiVersion, kind, metadata, roleRef, subjects, apiGroup, kind (+4 more)

### Community 103 - "containers"
Cohesion: 0.18
Nodes (11): args, env, image, livenessProbe, name, ports, readinessProbe, resources (+3 more)

### Community 104 - "Service minio"
Cohesion: 0.18
Nodes (11): Service minio, app, name, port, app, matchLabels, apiVersion, kind (+3 more)

### Community 105 - "Deployment intake-adapter"
Cohesion: 0.20
Nodes (10): apiVersion, kind, metadata, spec, Deployment intake-adapter, app, labels, replicas (+2 more)

### Community 106 - "spec"
Cohesion: 0.20
Nodes (10): to, app, spec, matchLabels, matchLabels, egress, podSelector, policyTypes (+2 more)

### Community 107 - ".github"
Cohesion: 0.32
Nodes (6): Checklist de PR: Nenhum dado ou nome de empresa, nenhum segredo, Checklist de PR: Versões pinadas (D-40), Checklist de PR: PROGRESS.md atualizado, se aplicável, Checklist de PR: Nenhuma classe D2 ou D3 em exemplos, fixtures ou logs (D-42), Convenções herdadas por todos os repositórios: issue form (tarefa), template de PR; CODEOWNERS e .editorconfig não são herdados, .github

### Community 108 - "intake-adapter/main_test.go"
Cohesion: 0.54
Nodes (7): loadConfig(), envOf(), minimal(), TestLoadConfigDefaults(), TestLoadConfigErrors(), TestLoadConfigOverrides(), config

### Community 109 - "schema"
Cohesion: 0.25
Nodes (8): schema, runs-on, steps, timeout-minutes, run, uses, with, persist-credentials

### Community 110 - "ports"
Cohesion: 0.29
Nodes (8): ports, podSelector, from, ports, port, protocol, ingress, ports

### Community 111 - "spec"
Cohesion: 0.25
Nodes (7): apiVersion, kind, spec, Deployment minio, replicas, strategy, type

### Community 112 - "PersistentVolumeClaim minio"
Cohesion: 0.25
Nodes (8): PersistentVolumeClaim minio, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 113 - "spec"
Cohesion: 0.25
Nodes (8): app, labels, template, volumes, metadata, spec, name, persistentVolumeClaim

### Community 115 - "Service intake-adapter"
Cohesion: 0.29
Nodes (7): Service intake-adapter, app, apiVersion, kind, metadata, spec, selector

### Community 116 - "initContainers"
Cohesion: 0.29
Nodes (7): command, image, name, resources, securityContext, volumeMounts, initContainers

### Community 117 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 118 - "ADR-0006: Modelos por rota no gateway: Decision-1.1, Switchyard, NVIDIA NIM e vLLM"
Cohesion: 0.33
Nodes (5): ADR-0006: Modelos por rota no gateway: Decision-1.1, Switchyard, NVIDIA NIM e vLLM, Consequências, Contexto, Decisão, Estado

### Community 119 - "ADR-0007: N2 roda dentro do pod do fix"
Cohesion: 0.33
Nodes (5): ADR-0007: N2 roda dentro do pod do fix, Consequências, Contexto, Decisão, Estado

### Community 120 - "ADR-0008: Executor próprio sobre o Argo, P6 descartado, e avaliador definido pela saída do workflow"
Cohesion: 0.33
Nodes (5): ADR-0008: Executor próprio sobre o Argo, P6 descartado, e avaliador definido pela saída do workflow, Consequências, Contexto, Decisão, Estado

### Community 121 - "ConfigMap intake-flags"
Cohesion: 0.40
Nodes (5): apiVersion, data, kind, metadata, ConfigMap intake-flags

### Community 122 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

## Knowledge Gaps
- **45 isolated node(s):** `github.com/open-eda-labs/intake-adapter`, `labs.demo:demo-service`, `KUBECONFIG`, `KUBECONFIG`, `io.github.open-eda-labs.alert.resolved` (+40 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 671 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **27 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `schemas/alert-event.yaml (envelope CloudEvents 1.0 com traceparent e dataref)` connect `triage-contract` to `P2 Laboratório base no notebook`, `test_schemas.py`, `CLAUDE.md`, `P3 Intake e Workflow de 4 passos`?**
  _High betweenness centrality (0.046) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `P5 Vuln fixer Maven, PR-only` (e.g. with `Dependência #13: snakeyaml 1.33 (CVE-2022-1471)` and `Dependência #14: h2 1.4.200 (CVE-2021-42392)`) actually correct?**
  _`P5 Vuln fixer Maven, PR-only` has 8 INFERRED edges - model-reasoned connections that need verification._
- **What connects `github.com/open-eda-labs/intake-adapter`, `labs.demo:demo-service`, `KUBECONFIG` to the rest of the system?**
  _45 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `triage-contract` be split into smaller, more focused modules?**
  _Cohesion score 0.08032786885245902 - nodes in this community are weakly interconnected._
- **Why does `schemas/recommendation.yaml (saída da triagem e do vuln fixer)` connect `triage-contract` to `test_schemas.py`, `PLANO_MESTRE.md`, `agent-workflows`, `CLAUDE.md`, `E0 Aprovação e governança`?**
  _High betweenness centrality (0.039) - this node is a cross-community bridge._
- **Should `P5 Vuln fixer Maven, PR-only` be split into smaller, more focused modules?**
  _Cohesion score 0.05195968645016797 - nodes in this community are weakly interconnected._
- **Why does `demo-service` connect `P5 Vuln fixer Maven, PR-only` to `agent-workflows`, `P2 Laboratório base no notebook`, `PLANO_MESTRE.md`, `CLAUDE.md`?**
  _High betweenness centrality (0.032) - this node is a cross-community bridge._