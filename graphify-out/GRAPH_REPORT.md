# Graph Report - user  (2026-12-10)

## Corpus Check
- 214 files · ~157,194 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 50 file(s) not represented in the graph (top: (none) 42, .properties 2, .jsonl 2)

## Summary
- 3269 nodes · 7529 edges · 214 communities (170 shown, 44 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 465 edges (avg confidence: 0.88)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- triage-contract
- demo-service
- P2 Laboratório base no notebook
- test_schemas.py
- PLANO_MESTRE.md
- server.go
- containers
- pytest
- CLAUDE.md
- jsonl.py
- _trial
- testing.T
- test_fix.py
- steps
- .github/.github/workflows/ci.yml
- Client
- test_triage_steps.py
- test_triage_e2e.py
- containers
- yamllint
- steps
- RoleBinding vuln-fixer-executor
- body
- P3 Intake e Workflow de 4 passos
- agent-step-images/.github/workflows/ci.yml
- agent-workflows/.github/workflows/ci.yml
- P6 Executor CI nativo atrás do contrato
- context.Context
- context.Context
- report.py
- fix.py
- n2-adapter
- D-27: Repositórios separados na GitHub organization open-eda-labs; dado ou código da empresa nunca entra nela
- maven-settings.yaml
- Design do intake-adapter (P3, G-P3)
- audit_test.go
- pathlib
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
- App.java
- grafana.go
- pathlib
- OrgJsonTest.java
- footprint.sh
- metadata
- metadata
- volumes
- check-model.sh
- volumes
- burst/main_test.go
- ollama.yaml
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
- test_report.py
- intake-adapter/main_test.go
- schema
- test_run.py
- spec
- PersistentVolumeClaim minio
- spec
- Service intake-adapter
- read_json
- securityContext
- ADR-0006: Modelos por rota no gateway: Decision-1.1, Switchyard, NVIDIA NIM e vLLM
- ADR-0007: N2 roda dentro do pod do fix
- ADR-0008: Executor próprio sobre o Argo, P6 descartado, e avaliador definido pela saída do workflow
- test_judge.py
- metadata
- burstgen_test.go
- workspace/AGENTS.md
- architecture/README.md
- github.com/open-eda-labs/intake-adapter
- metrics
- Routes.java
- ADR-0014: MinIO e mc numa imagem própria, construída do código-fonte
- run
- QueryRegistry
- on
- test_triage.py
- on
- test_gen.py
- QueryRegistry
- maven-cache.yaml
- judge.py
- Design: replay offline de P1 no `triage-eval`
- open-eda-labs.github.io/.github/workflows/ci.yml
- steps
- spec
- steps
- ADR-0004: Modelo padrão do laboratório
- make_event
- Ensaio no NIM (2026-12-08)
- Medição do vuln fixer (ADR-0005): última release, parent, lib e service
- steps
- intake-adapter.yaml
- steps
- E0 Aprovação e governança
- ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento
- argo
- securityContext
- zeroSource
- ADR-0011: Identificadores de código são D0; anonimizar só dado pessoal ou de cliente
- Critérios de parada de P1 (G-P1)
- Runbook: dependency_down
- Runbook: error_rate
- Runbook: latency
- Runbook: metric_drift
- Runbook: pool_saturation
- demo-latency-p95.yaml
- org.junit.jupiter.api.Test
- triage-eval
- test_allowed_fields.py
- D-31: Notificação no Slack com CTA "Revisar PR"; human-in-the-loop é o review do PR; o agente nunca faz merge
- demo-error-rate-5xx.yaml
- prometheus
- container
- demo-dependency-down.yaml
- File Structure
- data
- demo-metric-drift.yaml
- securityContext
- queries
- alert-triage.yaml
- volumeClaimTemplates
- securityContext
- templates
- FixtureCollector
- O design
- Gate da PoC (Fase 1)
- ecma
- Desenho
- ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5
- .scenarioName
- test_minio_reader
- ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib)
- existing
- env

## God Nodes (most connected - your core abstractions)
1. `P5 Vuln fixer Maven, PR-only` - 56 edges
2. `compute()` - 54 edges
3. `demo-service` - 51 edges
4. `triage-contract` - 42 edges
5. `make_run()` - 37 edges
6. `Client` - 35 edges
7. `client()` - 35 edges
8. `small_gates()` - 35 edges
9. `newEnv()` - 34 edges
10. `P3 Intake e Workflow de 4 passos` - 33 edges

## Surprising Connections (you probably didn't know these)
- `Qualidade do código (ADR-0012)` --references--> `failed()`  [INFERRED]
  open-eda-labs.github.io/docs/poc-gate.md → triage-eval/src/triage_eval/run.py
- `Decisão` --references--> `data`  [INFERRED]
  open-eda-labs.github.io/docs/adr/0009-fechamento-da-poc-escopo-e-definicoes.md → intake-adapter/internal/normalize/grafana.go
- `Campos permitidos do alerta` --references--> `data`  [INFERRED]
  triage-contract/docs/allowed-fields.md → intake-adapter/internal/normalize/grafana.go
- ``allowed-fields.md` no `triage-contract`` --references--> `data`  [INFERRED]
  triage-eval/docs/superpowers/specs/2026-12-07-triage-eval-replay-design.md → intake-adapter/internal/normalize/grafana.go
- `Juiz (`judge`)` --references--> `data`  [INFERRED]
  triage-eval/docs/superpowers/specs/2026-12-07-triage-eval-replay-design.md → intake-adapter/internal/normalize/grafana.go

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Escada de autonomia (D-25): Shadow E2, Recomendar E3, Aprovar E4, Auto-executar E5** — open_eda_labs_github_io_docs_plano_mestre_e2, open_eda_labs_github_io_docs_plano_mestre_e3, open_eda_labs_github_io_docs_plano_mestre_e4, open_eda_labs_github_io_docs_plano_mestre_e5 [EXTRACTED 1.00]
- **Classes de dado D0 a D3 (D-42)** — dataclass_d0, dataclass_d1, dataclass_d2, dataclass_d3 [EXTRACTED 1.00]
- **Caminho mínimo da PoC: P0, P1, P3, P5 (todo no laboratório)** — open_eda_labs_github_io_docs_plano_mestre_p0, open_eda_labs_github_io_docs_plano_mestre_p1, open_eda_labs_github_io_docs_plano_mestre_p3, open_eda_labs_github_io_docs_plano_mestre_p5 [EXTRACTED 1.00]
- **Workflow de triagem de quatro passos** — open_eda_labs_github_io_docs_plano_mestre_workflow_passo_1, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_2, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_3, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_4 [EXTRACTED 1.00]

## Communities (214 total, 44 thin omitted)

### Community 0 - "triage-contract"
Cohesion: 0.07
Nodes (50): D0 operacional, D1 interno, D2 pessoal (LGPD), D3 proibido, N3: sem versão corrigida na mesma linha (backport); fora de P5, schemas/alert-event.json, schemas/recommendation.schema.json, D-01: Cobrar independência do contrato entre as peças, não do produto que executa (+42 more)

### Community 1 - "demo-service"
Cohesion: 0.10
Nodes (53): Custo de saída do harness do N2 (G-P5), Troca para OpenHands, Aviso: dependências vulneráveis de propósito; não corrigir fora do pipeline do vuln fixer; ignorar Dependabot e alertas do GitHub, Matriz de bumps medida em 2026-11-15: 20 de 20 batem com a proposta (12 verdes, 8 falhas), Dependência #1: log4j-core (+ log4j-api) 2.14.1 (CVE-2021-44228), Dependência #2: commons-text 1.9 (CVE-2022-42889), Dependência #3: guava 31.1-jre (CVE-2023-2976), Dependência #4: commons-io 2.6 (CVE-2021-29425) (+45 more)

### Community 3 - "P2 Laboratório base no notebook"
Cohesion: 0.10
Nodes (31): eval/toolcalling/cases/, eval/toolcalling/report.md, eval/toolcalling/run.py, eval/toolcalling/tools/, lab/argo/values.yaml, lab/footprint.md, lab/k3s/, lab/tailscale.md (+23 more)

### Community 4 - "test_schemas.py"
Cohesion: 0.13
Nodes (17): cases(), load(), replaced(), string_leaves(), test_event_reference_matches_alert_event(), test_every_event_type_closes_data_with_ref(), test_every_invalid_example_has_a_rule(), test_invalid_example_fails_for_the_expected_reason() (+9 more)

### Community 5 - "PLANO_MESTRE.md"
Cohesion: 0.08
Nodes (65): Cenários de falha (latência, erro, OOM simulado com teto de 16 MB) em scenarios.yaml e chaos/run-scenarios.sh, demo-service como alvo da injeção de falhas do replay (cenários em chaos/), Contradição 1: P0 "Roda na empresa, sem infraestrutura nova" e "conjunto guardado em repositório interno", Contradição 2: Tabelas de etapas põem P0 e P1 na trilha Empresa, dependendo de Q-03, Q-04, Q-14, Contradição 3: G-P0 exige endpoint sancionado e autorização escrita: nunca passa, Contradição 4: P1 pede endpoint sancionado e avaliação cega e dupla; D-38 diz só Rafa, Contradição 5: Arquitetura de referência diz executor condicional (D-18), mas D-18 foi substituída, Contradição 6: "P0 e P1 primeiro; P2 e P3 em paralelo" contra P0 depender de P2 (+57 more)

### Community 6 - "server.go"
Cohesion: 0.10
Nodes (7): line, TestFakeConcorrente(), TestFakeDuplicata(), TestFakeFailNext(), TestFakeFailRate(), TestFakeFailRateZeroNeverFails(), NewFake()

### Community 7 - "containers"
Cohesion: 0.05
Nodes (38): apiVersion, data, kind, metadata, command, env, image, name (+30 more)

### Community 8 - "pytest"
Cohesion: 0.06
Nodes (70): strict_rmtree(), ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação, Como instalar, Consequências, Contexto, Decisão, Dívida paga (2026-12-08), Estado (+62 more)

### Community 9 - "CLAUDE.md"
Cohesion: 0.12
Nodes (23): Contenção do demo-service: escuta só 127.0.0.1; /chaos/* exige JWT HS256 (503 sem segredo); sem entrada HTTP crua em API vulnerável; NetworkPolicy de egress; container sem root, Perguntas para o Rafa na proposta (8): major bump N2 ou N3; critério do re-scan; família = 1 PR; caso artificial de groupId em property; Jetty como servidor; JDK 21 ou 25; quantas falhas no gate; ordem e base, ADR-0001: Convenção antes de configuração; YAML; gRPC entre serviços próprios, D-45 (a registrar no doc vivo): convenção antes de configuração, YAML, gRPC entre serviços próprios, YAML como formato de configuração, schemas e fixtures (JSON Schema escrito em YAML), ADR-0002: Base do demo-service e regras da medição de P5, Em aberto: o re-scan do PR zera só o advisory alvo ou todos os do pacote? (decidir antes de P5 N1), ADR-0003: Repositório central, página do projeto e memória em grafo (+15 more)

### Community 10 - "jsonl.py"
Cohesion: 0.12
Nodes (12): append_jsonl(), _line(), read_jsonl(), write_jsonl(), _File, _Query, _Rule, _case() (+4 more)

### Community 11 - "_trial"
Cohesion: 0.08
Nodes (26): Ensaio do N2 (2026-11-18), apply(), build_all(), build_steps(), edit_parent(), fail(), own_version(), patch_version() (+18 more)

### Community 12 - "testing.T"
Cohesion: 0.10
Nodes (51): NewDailyCap(), NewSemaphore(), TestDailyCap(), TestDailyCapConcorrente(), TestDailyCapDiaUTC(), TestSemaphore(), TestSemaphoreConcorrente(), TestSemaphoreReleaseSolto() (+43 more)

### Community 13 - "test_fix.py"
Cohesion: 0.07
Nodes (49): failure_kind(), release_plan(), fake_trial(), mk(), trial(), git_repo(), hook(), levels() (+41 more)

### Community 14 - "steps"
Cohesion: 0.08
Nodes (26): permissions, runs-on, steps, timeout-minutes, B, GITHUB_ACTOR, GITHUB_TOKEN, jobs (+18 more)

### Community 16 - ".github/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 18 - "Client"
Cohesion: 0.12
Nodes (6): ChatResult, Client, Endpoint, _int_or_none(), test_from_env(), test_from_env_vazio()

### Community 20 - "test_triage_steps.py"
Cohesion: 0.12
Nodes (27): message(), main(), decide(), load_env(), rec_recommended(), test_decide_evidencia_fora_do_caso_vira_failed(), test_decide_json_schema(), test_decide_modelo_fora_do_ar() (+19 more)

### Community 21 - "test_triage_e2e.py"
Cohesion: 0.16
Nodes (13): audit_lines(), env(), run_steps(), Slack, test_1_evento_invalido_para_antes_do_modelo_e_do_slack(), test_2_regra_sem_consultas_publica_failed(), test_3_modelo_fora_do_ar_ou_saida_invalida_publica_failed(), test_4_falha_do_slack_derruba_o_publish_e_audita() (+5 more)

### Community 22 - "containers"
Cohesion: 0.13
Nodes (15): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+7 more)

### Community 23 - "yamllint"
Cohesion: 0.13
Nodes (14): jobs, yamllint, name, on, workflow_call, permissions, contents, run (+6 more)

### Community 24 - "steps"
Cohesion: 0.10
Nodes (19): GITHUB_TOKEN, jobs, minio, runs-on, steps, timeout-minutes, name, on (+11 more)

### Community 26 - "RoleBinding vuln-fixer-executor"
Cohesion: 0.07
Nodes (31): kubernetes.io/service-account.name, ServiceAccount vuln-fixer-executor, Secret vuln-fixer-executor.service-account-token, Role vuln-fixer-executor, RoleBinding vuln-fixer-executor, annotations, name, apiVersion (+23 more)

### Community 27 - "body"
Cohesion: 0.15
Nodes (12): description, label, placeholder, body, attributes, id, type, validations (+4 more)

### Community 28 - "P3 Intake e Workflow de 4 passos"
Cohesion: 0.13
Nodes (28): gRPC entre serviços próprios; HTTP+JSON só nas bordas externas, audit/, intake-adapter/, tests/burst/, tests/injection-pt/, WorkflowEventBinding + WorkflowTemplate alert-triage, D-04: Intake adapter próprio na frente do Argo; nunca expor o Argo Server, D-12: Auditoria append-only desde o dia 1, fora do OTel; tracing reduzido a trace_id propagado (+20 more)

### Community 29 - "agent-step-images/.github/workflows/ci.yml"
Cohesion: 0.15
Nodes (17): runs-on, steps, timeout-minutes, jobs, image, lint, test, uses (+9 more)

### Community 30 - "agent-workflows/.github/workflows/ci.yml"
Cohesion: 0.08
Nodes (30): B, runs-on, steps, timeout-minutes, jobs, image, lint, test (+22 more)

### Community 31 - "P6 Executor CI nativo atrás do contrato"
Cohesion: 0.14
Nodes (26): Contradição 9: Q-09 "Bloqueia P5, E4" e P6 "Condicional (Q-09, Q-02)" contra D-28, Contradição 12: Tabela de custo com trial GitLab Ultimate, variante fora do escopo desde v1.5, Contradição 13: P5 diz E4 recebe vuln fixer, mas E4 depende de G-P6, docs/executor-comparison.md, drivers/gh-aw/, imagem do harness em agent-step-images, D-08: Três caminhos de consumo de IA: IDE ao gateway, chamada direta, harness headless PR-only, D-19: Executor de CI nativo é escolhido pelo SCM da empresa (+18 more)

### Community 32 - "context.Context"
Cohesion: 0.22
Nodes (7): Entry, errCode(), eventIDs(), traceparentOf(), item, request, server

### Community 33 - "context.Context"
Cohesion: 0.12
Nodes (8): Task 6: `internal/payload`: Store, Memory, minioStore, errDispatcher, errStore, eventFail, hang, probe

### Community 34 - "report.py"
Cohesion: 0.08
Nodes (41): Agreement, _parse(), _agreement_line(), _audit_problem(), _canary_metric(), _check_retry_cases(), _code_fix(), _Ctx (+33 more)

### Community 35 - "fix.py"
Cohesion: 0.08
Nodes (26): check_trace(), die(), ref(), adopt_rest(), combine(), count(), culprit(), event_doc() (+18 more)

### Community 36 - "n2-adapter"
Cohesion: 0.11
Nodes (4): Linha de base (Cline CLI 3.0.74, 2026-11-18), write_patches(), git(), open_pr()

### Community 37 - "D-27: Repositórios separados na GitHub organization open-eda-labs; dado ou código da empresa nunca entra nela"
Cohesion: 0.09
Nodes (19): name, permissions, contents, Checklist de PR: Nenhum dado ou nome de empresa, nenhum segredo, Checklist de PR: Versões pinadas (D-40), Checklist de PR: PROGRESS.md atualizado, se aplicável, Checklist de PR: Nenhuma classe D2 ou D3 em exemplos, fixtures ou logs (D-42), Convenções herdadas por todos os repositórios: issue form (tarefa), template de PR; CODEOWNERS e .editorconfig não são herdados (+11 more)

### Community 38 - "maven-settings.yaml"
Cohesion: 0.29
Nodes (6): apiVersion, data, settings.xml, kind, metadata, name

### Community 39 - "Design do intake-adapter (P3, G-P3)"
Cohesion: 0.20
Nodes (9): Abordagens consideradas, Anti-metas, Design do intake-adapter (P3, G-P3), Fica para quem constrói, Intenção, Metas, Não-metas, Não verificado (+1 more)

### Community 40 - "audit_test.go"
Cohesion: 0.08
Nodes (35): failingWriter, shortWriter, writerN, Task 10: `cmd/` e testes de rajada e injeção, hashOf(), Open(), entry(), TestClose() (+27 more)

### Community 41 - "pathlib"
Cohesion: 0.13
Nodes (20): events(), ev(), fake_run(), run(), osv_for(), run_scan(), go(), test_advisory_without_alias_has_no_aliases_key() (+12 more)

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
Cohesion: 0.29
Nodes (7): serviceAccountName, spec, automountServiceAccountToken, entrypoint, executor, volumeClaimGC, strategy

### Community 52 - "container"
Cohesion: 0.17
Nodes (12): drop, command, image, securityContext, volumeMounts, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem (+4 more)

### Community 53 - "test_publish_notify.py"
Cohesion: 0.10
Nodes (32): check_patches(), load_patches(), main(), pr_body(), pr_title(), event_name(), branch_of(), capture() (+24 more)

### Community 54 - "containers"
Cohesion: 0.12
Nodes (16): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+8 more)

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
Cohesion: 0.10
Nodes (20): apiVersion, ports, to, kind, key, operator, metadata, name (+12 more)

### Community 72 - "ConfigMap grafana-datasources"
Cohesion: 0.33
Nodes (5): apiVersion, data, kind, influxdb.yaml, ConfigMap grafana-datasources

### Community 73 - "test_adapter.py"
Cohesion: 0.07
Nodes (19): adapter(), test_empty_diff(), test_forbidden_diff_is_refused(), test_green_writes_patch_that_applies_on_the_input_repo(), test_prompt_carries_the_log_and_the_agent_gets_no_secret(), test_real_cline_against_fake_model(), test_red_verify_writes_nothing(), test_step_limit_and_timeout_stop_the_harness() (+11 more)

### Community 74 - "vuln-fix.yaml"
Cohesion: 0.40
Nodes (4): apiVersion, kind, metadata, name

### Community 75 - "templates"
Cohesion: 0.20
Nodes (10): name, templates, arguments, name, template, when, mutexes, name (+2 more)

### Community 77 - "grafana.go"
Cohesion: 0.08
Nodes (37): Task 2: `internal/contract`: schema, validador e deriva, Task 4: `internal/normalize`: Grafana para `alert-event`, BenchmarkValidate(), compile(), engine(), TestCopyMatchesPinnedOrigin(), TestExamples(), TestPatternEnforced() (+29 more)

### Community 78 - "pathlib"
Cohesion: 0.06
Nodes (26): n2_versions(), post(), recommendation(), traceparent(), validate(), main(), message(), check_patch() (+18 more)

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
Cohesion: 0.29
Nodes (7): name, claimName, volumes, configMap, emptyDir, name, persistentVolumeClaim

### Community 86 - "burst/main_test.go"
Cohesion: 0.19
Nodes (12): main(), newFlags(), run(), env(), roda(), TestFlagDefaults(), TestRunErrorFromBurst(), TestRunFailuresExitOne() (+4 more)

### Community 87 - "ollama.yaml"
Cohesion: 0.18
Nodes (10): apiVersion, kind, metadata, name, namespace, name, port, protocol (+2 more)

### Community 88 - "name"
Cohesion: 0.16
Nodes (15): kubernetes.io/service-account.name, apiVersion, data, kind, metadata, ConfigMap intake-flags, NetworkPolicy intake-adapter, annotations (+7 more)

### Community 89 - "volumes"
Cohesion: 0.29
Nodes (7): name, claimName, configMap, emptyDir, name, persistentVolumeClaim, volumes

### Community 90 - "jobs"
Cohesion: 0.10
Nodes (20): runs-on, steps, jobs, image, lint, test, uses, name (+12 more)

### Community 92 - "container"
Cohesion: 0.22
Nodes (9): command, env, image, securityContext, volumeMounts, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem (+1 more)

### Community 93 - "spec"
Cohesion: 0.25
Nodes (8): metadata, name, requests, accessModes, resources, metadata, spec, volumeClaimTemplates

### Community 94 - "Passos"
Cohesion: 0.29
Nodes (7): 1. Conferir o adapter e abrir o acesso, 2. Um webhook assinado, depois o Grafana, 3. Rajada pelo port-forward, 4. Comparar o cliente, a auditoria e o Argo, 5. Derrubar uma réplica do argo-server durante a rajada, 6. Modo síncrono e `--event-async-dispatch`, Passos

### Community 95 - "intake-adapter.yaml"
Cohesion: 0.25
Nodes (8): Role intake-adapter, apiVersion, kind, metadata, rules, apiGroups, resources, verbs

### Community 96 - "spec"
Cohesion: 0.29
Nodes (6): apiVersion, kind, spec, concurrencyPolicy, schedules, timezone

### Community 97 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 98 - "templates"
Cohesion: 0.25
Nodes (8): tasks, parameters, mutexes, dag, name, outputs, synchronization, templates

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
Cohesion: 0.17
Nodes (12): apiVersion, kind, metadata, spec, Deployment intake-adapter, app, labels, app (+4 more)

### Community 106 - "spec"
Cohesion: 0.13
Nodes (17): ports, to, podSelector, from, ports, app, spec, matchLabels (+9 more)

### Community 107 - "test_report.py"
Cohesion: 0.13
Nodes (53): compute(), _judge_lines(), _metrics_lines(), render(), Report, _tail_lines(), _unmeasured(), make_run() (+45 more)

### Community 108 - "intake-adapter/main_test.go"
Cohesion: 0.09
Nodes (29): exec(), loadConfig(), main(), newHTTPServer(), run(), serve(), envOf(), freeAddr() (+21 more)

### Community 109 - "schema"
Cohesion: 0.11
Nodes (18): jobs, lint, schema, uses, name, on, pull_request, push (+10 more)

### Community 110 - "test_run.py"
Cohesion: 0.08
Nodes (66): collector, description, query_id, rules, queries, rule_id, Finding, scan() (+58 more)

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
Cohesion: 0.33
Nodes (6): Service intake-adapter, apiVersion, kind, metadata, spec, ports

### Community 116 - "read_json"
Cohesion: 0.19
Nodes (14): main(), digest(), read_json(), work_dir(), write_json(), audit(), main(), test_publish_recusa_recommendation_invalida_sem_postar() (+6 more)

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

### Community 121 - "test_judge.py"
Cohesion: 0.17
Nodes (33): Handler, _check_resume(), _check_set_version(), judge_case(), judge_run(), answer(), judged(), mk() (+25 more)

### Community 122 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 123 - "burstgen_test.go"
Cohesion: 0.09
Nodes (36): alert, plan, Result, defaultClient(), Config, newPlan(), p95ms(), redeliveries() (+28 more)

### Community 138 - "metrics"
Cohesion: 0.10
Nodes (31): direction, go, no_go, direction, go, no_go, op, value (+23 more)

### Community 139 - "Routes.java"
Cohesion: 0.15
Nodes (6): Endpoint GET /chaos/scenarios, Endpoint GET /health, Endpoint GET /metrics, Endpoint GET /work, Endpoint POST /chaos/scenario, Routes

### Community 140 - "ADR-0014: MinIO e mc numa imagem própria, construída do código-fonte"
Cohesion: 0.29
Nodes (6): ADR-0014: MinIO e mc numa imagem própria, construída do código-fonte, Alternativas descartadas, Consequências, Contexto, Decisão, Estado

### Community 141 - "run"
Cohesion: 0.11
Nodes (16): Task 11: Relatório (`report`) e limiares, Task 9: Juiz (`judge`) e lista para o Gemma, _in_replay_set(), refuse_replay_set(), scan_run(), write_findings(), audit_sample(), audit_score() (+8 more)

### Community 142 - "QueryRegistry"
Cohesion: 0.06
Nodes (33): alert-triage Implementation Plan, Global Constraints, Review Focus, Task 1: intake-adapter grava o evento normalizado e passa `event-ref`, Task 2: triage-eval expõe `triage()`, Task 3: agent-workflows `steps/triage` e `workflows/alert-triage.yaml`, Collector, collector_failed() (+25 more)

### Community 143 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 144 - "test_triage.py"
Cohesion: 0.33
Nodes (7): answer(), call(), fake(), test_evidence_outside_registry_is_output_invalid(), test_failed_is_a_valid_recommendation(), test_minimal_event_and_evidence_recommend(), test_run_case_keeps_case_id_not_event_id()

### Community 145 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 146 - "test_gen.py"
Cohesion: 0.08
Nodes (33): Review Focus, Task 10: Auditoria cega (`audit`), Task 12: Documentação, `kill-criteria.md` e ensaio no NIM, Task 2: Esqueleto do pacote e contrato pinado, Task 3: Modelos, JSONL e registro de consultas, Task 4: Gerador e conjunto `v1` congelado, Task 5: Cliente da API compatível com OpenAI, Task 7: Runner (`run`) (+25 more)

### Community 147 - "QueryRegistry"
Cohesion: 0.18
Nodes (11): _evidence(), _fill(), generate(), _hex(), _pick_insufficient(), _pick_signals(), QueryRegistry, test_known() (+3 more)

### Community 148 - "maven-cache.yaml"
Cohesion: 0.20
Nodes (9): apiVersion, kind, metadata, name, storage, requests, spec, accessModes (+1 more)

### Community 149 - "judge.py"
Cohesion: 0.11
Nodes (22): _cell(), data_records(), _data_rows(), _per_type(), _pool(), _records(), _refuse_all(), _review_row() (+14 more)

### Community 150 - "Design: replay offline de P1 no `triage-eval`"
Cohesion: 0.17
Nodes (11): Abordagens consideradas, Anti-objetivos, Decidido pelo Rafa, Decidido pelo Rafa em 2026-12-08, Decisões do Claude (revisáveis pelo Rafa), Deixado ao construtor, Design: replay offline de P1 no `triage-eval`, Intenção (+3 more)

### Community 151 - "open-eda-labs.github.io/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 152 - "steps"
Cohesion: 0.11
Nodes (18): jobs, lint, test, uses, name, on, pull_request, push (+10 more)

### Community 153 - "spec"
Cohesion: 0.15
Nodes (13): parameters, serviceAccountName, name, spec, arguments, automountServiceAccountToken, entrypoint, executor (+5 more)

### Community 154 - "steps"
Cohesion: 0.10
Nodes (20): jobs, lint, schemas, uses, name, on, pull_request, push (+12 more)

### Community 155 - "ADR-0004: Modelo padrão do laboratório"
Cohesion: 0.33
Nodes (5): ADR-0004: Modelo padrão do laboratório, Consequências, Contexto, Decisão, Estado

### Community 156 - "make_event"
Cohesion: 0.17
Nodes (16): fetch_event(), main(), minio_reader(), read(), test_fetch_event_id_diferente(), test_fetch_event_invalido_pelo_contrato(), test_fetch_event_no_limite_de_tamanho(), test_fetch_event_ref_passa_bucket_e_chave() (+8 more)

### Community 157 - "Ensaio no NIM (2026-12-08)"
Cohesion: 0.22
Nodes (8): Casos, Comandos, Ensaio no NIM (2026-12-08), Juiz, Modelos, O que quebrou, Observações, Resultado por caso

### Community 158 - "Medição do vuln fixer (ADR-0005): última release, parent, lib e service"
Cohesion: 0.25
Nodes (7): Como foi medido, Conferência final, Fecho, Limites desta medição, Medição do vuln fixer (ADR-0005): última release, parent, lib e service, Reexecução depois da revisão externa (2026-11-17), Segunda rodada: o serviço depois da release de parent e lib (2026-11-18)

### Community 159 - "steps"
Cohesion: 0.10
Nodes (19): GITHUB_TOKEN, runs-on, steps, timeout-minutes, jobs, image, name, on (+11 more)

### Community 160 - "intake-adapter.yaml"
Cohesion: 0.25
Nodes (7): ServiceAccount intake-adapter, Secret intake-adapter-argo-token, apiVersion, kind, type, apiVersion, kind

### Community 161 - "steps"
Cohesion: 0.10
Nodes (19): GITHUB_TOKEN, runs-on, steps, timeout-minutes, jobs, image, name, on (+11 more)

### Community 162 - "E0 Aprovação e governança"
Cohesion: 0.15
Nodes (16): Com 8 casos N2, a meta de 80% do G-P5 exige que o N2 resolva pelo menos 4, Contradição 7: G-PoC lista quatro condições sem G-P5, que D-37 exige, ADR unificado de E0, docs/replay-report.md, kill-criteria.md da Fase 2, D-05: Argo Workflows é a camada neutra de triagem, E0 Aprovação e governança, G-E0 (+8 more)

### Community 163 - "ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento"
Cohesion: 0.29
Nodes (6): ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento, Como instalar, Consequências, Contexto, Decisão, Estado

### Community 164 - "argo"
Cohesion: 0.12
Nodes (15): argo, wfClient, config, A confirmar no cluster, Pré-requisitos, Registro dos resultados, Roteiro do dia 3 (G-P3): intake-adapter contra o Argo real, Respostas da revisão do construtor (+7 more)

### Community 165 - "securityContext"
Cohesion: 0.33
Nodes (6): type, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 167 - "ADR-0011: Identificadores de código são D0; anonimizar só dado pessoal ou de cliente"
Cohesion: 0.33
Nodes (5): ADR-0011: Identificadores de código são D0; anonimizar só dado pessoal ou de cliente, Consequências, Contexto, Decisão, Estado

### Community 168 - "Critérios de parada de P1 (G-P1)"
Cohesion: 0.33
Nodes (6): Critérios de parada de P1 (G-P1), Em aberto para o Rafa, Entre os limiares, Limiares, Modelos, O que o veredicto olha

### Community 169 - "Runbook: dependency_down"
Cohesion: 0.33
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: dependency_down, Sintoma

### Community 170 - "Runbook: error_rate"
Cohesion: 0.33
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: error_rate, Sintoma

### Community 171 - "Runbook: latency"
Cohesion: 0.33
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: latency, Sintoma

### Community 172 - "Runbook: metric_drift"
Cohesion: 0.33
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: metric_drift, Sintoma

### Community 173 - "Runbook: pool_saturation"
Cohesion: 0.33
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: pool_saturation, Sintoma

### Community 174 - "demo-latency-p95.yaml"
Cohesion: 0.18
Nodes (10): db, slow-query-stats, deploys, recent-deploys, loki, slow-request-logs, prometheus, http-request-rate (+2 more)

### Community 176 - "org.junit.jupiter.api.Test"
Cohesion: 0.27
Nodes (3): Resultado por pacote, AppIntegrationTest, CommonsConfiguration2Test

### Community 179 - "test_allowed_fields.py"
Cohesion: 0.38
Nodes (8): rows(), test_classes_valid(), test_no_duplicate_rows(), test_only_rule_name_is_withheld(), test_rule_name_not_sent(), test_sent_column_is_sim_or_nao(), test_table_matches_schema(), Task 1: `allowed-fields.md` no `triage-contract`

### Community 180 - "D-31: Notificação no Slack com CTA "Revisar PR"; human-in-the-loop é o review do PR; o agente nunca faz merge"
Cohesion: 0.23
Nodes (10): Lacuna: Quem cria o GitHub App do passo de publicação (D-31) e onde fica a chave, passo de publicação sem modelo, D-02: Fase 1 e degraus Shadow/Recomendar read-only, sem credencial de escrita; exceção: passo de publicação do vuln fixer com token curto de GitHub App só para branch e PR draft no demo-service, D-31: Notificação no Slack com CTA "Revisar PR"; human-in-the-loop é o review do PR; o agente nunca faz merge, D-41: Slack do laboratório por incoming webhook, CTA "Revisar PR" como link em texto; botão com feedback só depois do intake (P3), R-04: Token de escrita ao alcance do executor, Fluxo de Git: main nasce com README vazio; depois sempre PR draft, sem merge pelo agente, GitHub App de curta duração (+2 more)

### Community 181 - "demo-error-rate-5xx.yaml"
Cohesion: 0.20
Nodes (9): deploys, config-changes, recent-deploys, loki, dependency-error-logs, error-stack-traces, prometheus, http-5xx-ratio (+1 more)

### Community 182 - "prometheus"
Cohesion: 0.20
Nodes (9): db, open-connections-by-client, slow-query-stats, loki, connection-timeout-logs, prometheus, hikari-active-connections, hikari-pending-threads (+1 more)

### Community 183 - "container"
Cohesion: 0.20
Nodes (10): command, env, image, volumeMounts, name, value, valueFrom, container (+2 more)

### Community 184 - "demo-dependency-down.yaml"
Cohesion: 0.22
Nodes (8): deploys, recent-deploys, loki, auth-failure-logs, dependency-connect-logs, prometheus, dependency-probe-success, outbound-error-ratio

### Community 189 - "File Structure"
Cohesion: 0.07
Nodes (32): File Structure, Global Constraints, intake-adapter Implementation Plan, Review Focus, Task 11: Imagem, CI, README e roteiro de cluster, Task 12: Manifestos no `lab-infra` (repositório separado), Task 13: Fechamento, Task 1: Esqueleto do módulo e conferência do cliente Argo (+24 more)

### Community 190 - "data"
Cohesion: 0.28
Nodes (6): data, event, Global Constraints, Replay offline de P1 (`triage-eval`): plano de implementação, Objetivos, Runner (`run`)

### Community 191 - "demo-metric-drift.yaml"
Cohesion: 0.25
Nodes (7): deploys, recent-deploys, loki, metric-registration-logs, prometheus, metric-baseline-comparison, upstream-request-rate

### Community 192 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 193 - "queries"
Cohesion: 0.29
Nodes (6): collector, description, query_id, rules, queries, rule_id

### Community 194 - "alert-triage.yaml"
Cohesion: 0.33
Nodes (5): apiVersion, kind, metadata, name, metadata

### Community 195 - "volumeClaimTemplates"
Cohesion: 0.33
Nodes (6): storage, requests, accessModes, resources, volumeClaimTemplates, spec

### Community 196 - "securityContext"
Cohesion: 0.40
Nodes (5): drop, securityContext, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem

### Community 197 - "templates"
Cohesion: 0.40
Nodes (5): templates, name, template, name, steps

### Community 200 - "FixtureCollector"
Cohesion: 0.25
Nodes (5): FixtureCollector, gather(), test_fixture_collector_valor_e_padrao(), test_fixture_vazia_e_sem_resultados(), test_gather_regra_desconhecida_e_arquivo_ausente()

### Community 201 - "O design"
Cohesion: 0.20
Nodes (10): `allowed-fields.md` no `triage-contract`, Auditoria cega (`audit`), Caso e gabarito, CI, Consultas fixas, Gate de canários (`canary`), Juiz (`judge`), Layout do repositório (+2 more)

### Community 202 - "Gate da PoC (Fase 1)"
Cohesion: 0.25
Nodes (8): Avanço, G-P0: preparação (versão de laboratório), G-P1: replay, G-P2: laboratório base, G-P3: intake e triagem, G-P5: vuln fixer, Gate da PoC (Fase 1), Qualidade do código (ADR-0012)

### Community 204 - "Desenho"
Cohesion: 0.33
Nodes (6): Autenticação, Desenho, Estrutura do repositório, Fluxo de uma entrega, Limites e auditoria, Normalização do Grafana

### Community 205 - "ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5"
Cohesion: 0.33
Nodes (5): ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5, Consequências, Contexto, Decisão, Estado

### Community 209 - "ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib)"
Cohesion: 0.33
Nodes (5): ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib), Consequências, Contexto, Decisão, Estado

### Community 213 - "env"
Cohesion: 0.50
Nodes (4): env, name, value, valueFrom

## Knowledge Gaps
- **45 isolated node(s):** `github.com/open-eda-labs/intake-adapter`, `triage-eval`, `labs.demo:demo-service`, `KUBECONFIG`, `KUBECONFIG` (+40 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1098 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **44 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Medição de 2026-12-08` connect `pytest` to `context.Context`, `report.py`, `test_report.py`, `grafana.go`, `QueryRegistry`, `test_judge.py`, `burstgen_test.go`, `File Structure`?**
  _High betweenness centrality (0.105) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `P5 Vuln fixer Maven, PR-only` (e.g. with `Dependência #13: snakeyaml 1.33 (CVE-2022-1471)` and `Dependência #14: h2 1.4.200 (CVE-2021-42392)`) actually correct?**
  _`P5 Vuln fixer Maven, PR-only` has 8 INFERRED edges - model-reasoned connections that need verification._
- **What connects `github.com/open-eda-labs/intake-adapter`, `triage-eval`, `labs.demo:demo-service` to the rest of the system?**
  _45 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `triage-contract` be split into smaller, more focused modules?**
  _Cohesion score 0.07132867132867132 - nodes in this community are weakly interconnected._
- **Why does `schemas/alert-event.yaml (envelope CloudEvents 1.0 com traceparent e dataref)` connect `triage-contract` to `CLAUDE.md`, `test_schemas.py`, `PLANO_MESTRE.md`?**
  _High betweenness centrality (0.069) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `compute()` (e.g. with `Medição de 2026-12-08` and `Agreement`) actually correct?**
  _`compute()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `demo-service` be split into smaller, more focused modules?**
  _Cohesion score 0.10401002506265664 - nodes in this community are weakly interconnected._