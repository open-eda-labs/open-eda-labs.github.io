# Graph Report - user  (2026-12-08)

## Corpus Check
- 186 files · ~140,408 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 95 file(s) not represented in the graph (top: .edn 48, (none) 40, .properties 2)
- WARNING: 95 of 293 files seen (32%) have no supported extractor and are missing from this graph entirely. It may look complete while representing only part of the codebase.

## Summary
- 2721 nodes · 6482 edges · 183 communities (148 shown, 35 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 423 edges (avg confidence: 0.88)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- triage-contract
- demo-service
- P2 Laboratório base no notebook
- test_schemas.py
- PLANO_MESTRE.md
- server.go
- burstgen_test.go
- pytest
- P5 Vuln fixer Maven, PR-only
- triage-contract/.github/workflows/ci.yml
- fix.py
- testing.T
- test_fix.py
- steps
- .github/.github/workflows/ci.yml
- File Structure
- lab-infra/.github/workflows/ci.yml
- .grafana
- containers
- yamllint
- org.junit.jupiter.api.Test
- RoleBinding vuln-fixer-executor
- body
- benchHandlerWith
- agent-step-images/.github/workflows/ci.yml
- agent-workflows/.github/workflows/ci.yml
- PLANO_MESTRE.md
- context.Context
- test_canary.py
- test_scan.py
- triage-eval/.github/workflows/ci.yml
- n2-adapter
- QueryRegistry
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
- grafana.go
- CLAUDE.md
- Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)
- footprint.sh
- metadata
- metadata
- volumes
- check-model.sh
- volumes
- burst/main_test.go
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
- report.py
- intake-adapter/main_test.go
- schema
- test_run.py
- spec
- PersistentVolumeClaim minio
- spec
- Service intake-adapter
- initContainers
- securityContext
- ADR-0006: Modelos por rota no gateway: Decision-1.1, Switchyard, NVIDIA NIM e vLLM
- ADR-0007: N2 roda dentro do pod do fix
- ADR-0008: Executor próprio sobre o Argo, P6 descartado, e avaliador definido pela saída do workflow
- test_judge.py
- metadata
- ecma
- workspace/AGENTS.md
- architecture/README.md
- github.com/open-eda-labs/intake-adapter
- metrics
- Routes.java
- pytest
- run
- Case
- Client
- contract/__init__.py
- demo-service/.github/workflows/ci.yml
- test_gen.py
- bytes.Buffer
- App.java
- ADR-0004: Modelo padrão do laboratório
- Design: replay offline de P1 no `triage-eval`
- open-eda-labs.github.io/.github/workflows/ci.yml
- steps
- injection_test.go
- steps
- test_allowed_fields.py
- data
- Ensaio no NIM (2026-12-08)
- Medição do vuln fixer (ADR-0005): última release, parent, lib e service
- O design
- intake-adapter.yaml
- WorkflowEventBinding + WorkflowTemplate alert-triage
- Desenho
- ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento
- zeroSource
- securityContext
- ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5
- ADR-0011: Identificadores de código são D0; anonimizar só dado pessoal ou de cliente
- Critérios de parada de P1 (G-P1)
- Runbook: dependency_down
- Runbook: error_rate
- Runbook: latency
- Runbook: metric_drift
- Runbook: pool_saturation
- Review Focus
- triage-eval
- ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib)

## God Nodes (most connected - your core abstractions)
1. `P5 Vuln fixer Maven, PR-only` - 56 edges
2. `compute()` - 54 edges
3. `demo-service` - 51 edges
4. `triage-contract` - 42 edges
5. `make_run()` - 37 edges
6. `client()` - 35 edges
7. `small_gates()` - 35 edges
8. `Case` - 33 edges
9. `P3 Intake e Workflow de 4 passos` - 33 edges
10. `newEnv()` - 32 edges

## Surprising Connections (you probably didn't know these)
- `Decisão` --references--> `data`  [INFERRED]
  open-eda-labs.github.io/docs/adr/0009-fechamento-da-poc-escopo-e-definicoes.md → intake-adapter/internal/normalize/grafana.go
- `Campos permitidos do alerta` --references--> `data`  [INFERRED]
  triage-contract/docs/allowed-fields.md → intake-adapter/internal/normalize/grafana.go
- `Global Constraints` --references--> `data`  [INFERRED]
  triage-eval/docs/superpowers/plans/2026-12-08-triage-eval-replay.md → intake-adapter/internal/normalize/grafana.go
- `Medição de 2026-12-08` --references--> `Run()`  [INFERRED]
  open-eda-labs.github.io/docs/adr/0012-ub-mode-crap-duplicacao-e-mutacao.md → intake-adapter/internal/burstgen/burstgen.go
- `Task 1: `allowed-fields.md` no `triage-contract`` --references--> `data`  [INFERRED]
  triage-eval/docs/superpowers/plans/2026-12-08-triage-eval-replay.md → intake-adapter/internal/normalize/grafana.go

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Escada de autonomia (D-25): Shadow E2, Recomendar E3, Aprovar E4, Auto-executar E5** — open_eda_labs_github_io_docs_plano_mestre_e2, open_eda_labs_github_io_docs_plano_mestre_e3, open_eda_labs_github_io_docs_plano_mestre_e4, open_eda_labs_github_io_docs_plano_mestre_e5 [EXTRACTED 1.00]
- **Classes de dado D0 a D3 (D-42)** — dataclass_d0, dataclass_d1, dataclass_d2, dataclass_d3 [EXTRACTED 1.00]
- **Caminho mínimo da PoC: P0, P1, P3, P5 (todo no laboratório)** — open_eda_labs_github_io_docs_plano_mestre_p0, open_eda_labs_github_io_docs_plano_mestre_p1, open_eda_labs_github_io_docs_plano_mestre_p3, open_eda_labs_github_io_docs_plano_mestre_p5 [EXTRACTED 1.00]
- **Workflow de triagem de quatro passos** — open_eda_labs_github_io_docs_plano_mestre_workflow_passo_1, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_2, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_3, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_4 [EXTRACTED 1.00]

## Communities (183 total, 35 thin omitted)

### Community 0 - "triage-contract"
Cohesion: 0.08
Nodes (44): D0 operacional, D1 interno, D2 pessoal (LGPD), D3 proibido, schemas/recommendation.schema.json, D-01: Cobrar independência do contrato entre as peças, não do produto que executa, D-09: Contrato de modelo: Chat Completions stateless, tools em JSON Schema, nomes lógicos, sem depender de tool_choice, D-10: Evento: envelope CloudEvents com data próprio; duplicata definida por source + id (+36 more)

### Community 1 - "demo-service"
Cohesion: 0.13
Nodes (41): Aviso: dependências vulneráveis de propósito; não corrigir fora do pipeline do vuln fixer; ignorar Dependabot e alertas do GitHub, Matriz de bumps medida em 2026-11-15: 20 de 20 batem com a proposta (12 verdes, 8 falhas), Dependência #1: log4j-core (+ log4j-api) 2.14.1 (CVE-2021-44228), Dependência #2: commons-text 1.9 (CVE-2022-42889), Dependência #3: guava 31.1-jre (CVE-2023-2976), Dependência #4: commons-io 2.6 (CVE-2021-29425), Dependência #5: httpclient 4.5.12 (CVE-2020-13956), Dependência #6: nimbus-jose-jwt 9.31 (CVE-2023-52428) (+33 more)

### Community 3 - "P2 Laboratório base no notebook"
Cohesion: 0.09
Nodes (35): gRPC entre serviços próprios; HTTP+JSON só nas bordas externas, Contradição 6: "P0 e P1 primeiro; P2 e P3 em paralelo" contra P0 depender de P2, eval/toolcalling/cases/, eval/toolcalling/report.md, eval/toolcalling/run.py, eval/toolcalling/tools/, lab/argo/values.yaml, lab/footprint.md (+27 more)

### Community 4 - "test_schemas.py"
Cohesion: 0.13
Nodes (17): cases(), load(), replaced(), string_leaves(), test_event_reference_matches_alert_event(), test_every_event_type_closes_data_with_ref(), test_every_invalid_example_has_a_rule(), test_invalid_example_fails_for_the_expected_reason() (+9 more)

### Community 5 - "PLANO_MESTRE.md"
Cohesion: 0.09
Nodes (45): Cenários de falha (latência, erro, OOM simulado com teto de 16 MB) em scenarios.yaml e chaos/run-scenarios.sh, demo-service como alvo da injeção de falhas do replay (cenários em chaos/), Contradição 1: P0 "Roda na empresa, sem infraestrutura nova" e "conjunto guardado em repositório interno", Contradição 2: Tabelas de etapas põem P0 e P1 na trilha Empresa, dependendo de Q-03, Q-04, Q-14, Contradição 3: G-P0 exige endpoint sancionado e autorização escrita: nunca passa, Contradição 4: P1 pede endpoint sancionado e avaliação cega e dupla; D-38 diz só Rafa, Contradição 7: G-PoC lista quatro condições sem G-P5, que D-37 exige, Contradição 8: Caminho mínimo: princípios P0, P1, P3, P5; tabela sem P5 (+37 more)

### Community 6 - "server.go"
Cohesion: 0.13
Nodes (3): line, writerN, alert

### Community 7 - "burstgen_test.go"
Cohesion: 0.16
Nodes (23): defaultClient(), p95ms(), Run(), base(), deliverCom(), servidor(), TestDefaultClient(), TestDeliverBadURL() (+15 more)

### Community 8 - "pytest"
Cohesion: 0.10
Nodes (46): ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação, Como instalar, Consequências, Contexto, Decisão, Dívida paga (2026-12-08), Estado, Medição de 2026-12-08 (+38 more)

### Community 9 - "P5 Vuln fixer Maven, PR-only"
Cohesion: 0.08
Nodes (49): demo-service como alvo dos PRs draft do vuln fixer, Contradição 5: Arquitetura de referência diz executor condicional (D-18), mas D-18 foi substituída, Contradição 9: Q-09 "Bloqueia P5, E4" e P6 "Condicional (Q-09, Q-02)" contra D-28, Contradição 12: Tabela de custo com trial GitLab Ultimate, variante fora do escopo desde v1.5, Contradição 13: P5 diz E4 recebe vuln fixer, mas E4 depende de G-P6, Lacuna: Quem cria o GitHub App do passo de publicação (D-31) e onde fica a chave, CronWorkflow vuln-scan, docs/executor-comparison.md (+41 more)

### Community 10 - "triage-contract/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 11 - "fix.py"
Cohesion: 0.08
Nodes (27): check_trace(), die(), ref(), apply(), count(), culprit(), edit_parent(), fail() (+19 more)

### Community 12 - "testing.T"
Cohesion: 0.10
Nodes (51): Task 1: Esqueleto do módulo e conferência do cliente Argo, New(), Name(), TestFakeConcorrente(), TestFakeDuplicata(), TestFakeFailNext(), TestFakeFailRate(), TestFakeFailRateZeroNeverFails() (+43 more)

### Community 13 - "test_fix.py"
Cohesion: 0.10
Nodes (36): patch_version(), release_plan(), fake_trial(), mk(), trial(), git_repo(), hook(), levels() (+28 more)

### Community 14 - "steps"
Cohesion: 0.12
Nodes (16): steps, B, GITHUB_ACTOR, GITHUB_TOKEN, env, name, run, uses (+8 more)

### Community 16 - ".github/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 18 - "File Structure"
Cohesion: 0.07
Nodes (29): File Structure, Global Constraints, intake-adapter Implementation Plan, Review Focus, Task 11: Imagem, CI, README e roteiro de cluster, Task 13: Fechamento, Task 3: `internal/verify`: HMAC e janela, Task 4: `internal/normalize`: Grafana para `alert-event` (+21 more)

### Community 20 - "lab-infra/.github/workflows/ci.yml"
Cohesion: 0.25
Nodes (7): name, on, pull_request, push, permissions, contents, branches

### Community 21 - ".grafana"
Cohesion: 0.24
Nodes (7): Entry, errCode(), eventIDs(), traceparentOf(), item, request, server

### Community 22 - "containers"
Cohesion: 0.13
Nodes (15): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+7 more)

### Community 23 - "yamllint"
Cohesion: 0.13
Nodes (14): jobs, yamllint, name, on, workflow_call, permissions, contents, run (+6 more)

### Community 24 - "org.junit.jupiter.api.Test"
Cohesion: 0.12
Nodes (6): Resultado por pacote, Health, AppIntegrationTest, CommonsConfiguration2Test, JacksonDatabindTest, OrgJsonTest

### Community 26 - "RoleBinding vuln-fixer-executor"
Cohesion: 0.07
Nodes (31): kubernetes.io/service-account.name, ServiceAccount vuln-fixer-executor, Secret vuln-fixer-executor.service-account-token, Role vuln-fixer-executor, RoleBinding vuln-fixer-executor, annotations, name, apiVersion (+23 more)

### Community 27 - "body"
Cohesion: 0.15
Nodes (12): description, label, placeholder, body, attributes, id, type, validations (+4 more)

### Community 28 - "benchHandlerWith"
Cohesion: 0.31
Nodes (9): benchBody(), benchHandler(), benchHandlerWith(), BenchmarkGrafana(), BenchmarkGrafanaArgoLatency(), BenchmarkGrafanaParallel(), benchPost(), sign() (+1 more)

### Community 29 - "agent-step-images/.github/workflows/ci.yml"
Cohesion: 0.15
Nodes (17): runs-on, steps, timeout-minutes, jobs, image, lint, test, uses (+9 more)

### Community 30 - "agent-workflows/.github/workflows/ci.yml"
Cohesion: 0.09
Nodes (26): B, runs-on, steps, timeout-minutes, jobs, image, lint, test (+18 more)

### Community 31 - "PLANO_MESTRE.md"
Cohesion: 0.08
Nodes (44): WSL2, Contradição 14: CLAUDE.md do handoff dizia "export da versão 1.7"; o plano é v1.8, audit/, intake-adapter/, schemas/alert-event.json, tests/burst/, tests/injection-pt/, D-04: Intake adapter próprio na frente do Argo; nunca expor o Argo Server (+36 more)

### Community 32 - "context.Context"
Cohesion: 0.06
Nodes (32): plan, Result, argo, wfClient, config, A confirmar no cluster, Pré-requisitos, Registro dos resultados (+24 more)

### Community 33 - "test_canary.py"
Cohesion: 0.15
Nodes (20): Finding, _in_replay_set(), refuse_replay_set(), scan(), scan_run(), write_findings(), test_ancestor_and_symlink_skip_replay_set(), test_clean_dir() (+12 more)

### Community 34 - "test_scan.py"
Cohesion: 0.10
Nodes (21): n2_versions(), recommendation(), traceparent(), validate(), events(), main(), scan(), test_check_trace_one_trace_per_round() (+13 more)

### Community 35 - "triage-eval/.github/workflows/ci.yml"
Cohesion: 0.25
Nodes (7): name, on, pull_request, push, permissions, contents, branches

### Community 36 - "n2-adapter"
Cohesion: 0.15
Nodes (3): Custo de saída do harness do N2 (G-P5), Linha de base (Cline CLI 3.0.74, 2026-11-18), Troca para OpenHands

### Community 37 - "QueryRegistry"
Cohesion: 0.12
Nodes (15): _evidence(), _fill(), generate(), _hex(), _pick_insufficient(), _pick_signals(), Evidence, _Model (+7 more)

### Community 38 - "maven-settings.yaml"
Cohesion: 0.29
Nodes (6): apiVersion, data, settings.xml, kind, metadata, name

### Community 39 - "Design do intake-adapter (P3, G-P3)"
Cohesion: 0.22
Nodes (8): Abordagens consideradas, Design do intake-adapter (P3, G-P3), Fica para quem constrói, Intenção, Metas, Não-metas, Não verificado, Restrições

### Community 40 - "audit_test.go"
Cohesion: 0.11
Nodes (24): Task 10: `cmd/` e testes de rajada e injeção, Log, hashOf(), Open(), entry(), TestClose(), TestConcurrentAppendVerifies(), TestFailedWriteDoesNotAdvanceChain() (+16 more)

### Community 41 - "publish.py"
Cohesion: 0.27
Nodes (4): post(), existing(), git(), open_pr()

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
Cohesion: 0.10
Nodes (28): main(), message(), check_patches(), main(), pr_body(), event_name(), test_contract_copy_matches_pinned_origin(), branch_of() (+20 more)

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
Cohesion: 0.12
Nodes (15): apiVersion, ports, kind, key, operator, metadata, name, namespace (+7 more)

### Community 72 - "ConfigMap grafana-datasources"
Cohesion: 0.33
Nodes (5): apiVersion, data, kind, influxdb.yaml, ConfigMap grafana-datasources

### Community 73 - "test_adapter.py"
Cohesion: 0.12
Nodes (11): adapter(), test_empty_diff(), test_forbidden_diff_is_refused(), test_green_writes_patch_that_applies_on_the_input_repo(), test_prompt_carries_the_log_and_the_agent_gets_no_secret(), test_real_cline_against_fake_model(), test_red_verify_writes_nothing(), test_step_limit_and_timeout_stop_the_harness() (+3 more)

### Community 74 - "vuln-fix.yaml"
Cohesion: 0.40
Nodes (4): apiVersion, kind, metadata, name

### Community 75 - "templates"
Cohesion: 0.29
Nodes (7): templates, arguments, name, template, when, name, steps

### Community 76 - "securityContext"
Cohesion: 0.40
Nodes (5): drop, securityContext, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem

### Community 77 - "grafana.go"
Cohesion: 0.09
Nodes (31): Task 2: `internal/contract`: schema, validador e deriva, BenchmarkValidate(), compile(), engine(), TestCopyMatchesPinnedOrigin(), TestExamples(), TestPatternEnforced(), Validate() (+23 more)

### Community 78 - "CLAUDE.md"
Cohesion: 0.08
Nodes (36): Contenção do demo-service: escuta só 127.0.0.1; /chaos/* exige JWT HS256 (503 sem segredo); sem entrada HTTP crua em API vulnerável; NetworkPolicy de egress; container sem root, Perguntas para o Rafa na proposta (8): major bump N2 ou N3; critério do re-scan; família = 1 PR; caso artificial de groupId em property; Jetty como servidor; JDK 21 ou 25; quantas falhas no gate; ordem e base, Checklist de PR: Nenhum dado ou nome de empresa, nenhum segredo, Checklist de PR: Versões pinadas (D-40), Checklist de PR: PROGRESS.md atualizado, se aplicável, Checklist de PR: Nenhuma classe D2 ou D3 em exemplos, fixtures ou logs (D-42), Convenções herdadas por todos os repositórios: issue form (tarefa), template de PR; CODEOWNERS e .editorconfig não são herdados, N3: sem versão corrigida na mesma linha (backport); fora de P5 (+28 more)

### Community 79 - "Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)"
Cohesion: 0.22
Nodes (8): name, on, pull_request, push, permissions, contents, branches, Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)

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

### Community 86 - "burst/main_test.go"
Cohesion: 0.19
Nodes (12): main(), newFlags(), run(), env(), roda(), TestFlagDefaults(), TestRunErrorFromBurst(), TestRunFailuresExitOne() (+4 more)

### Community 87 - "E0 Aprovação e governança"
Cohesion: 0.17
Nodes (14): Regras da org (perfil): só dados sintéticos ou públicos; tudo como código; PR com agente sem merge; classes D0-D3; convenção antes de configuração, ADR unificado de E0, kill-criteria.md da Fase 2, D-05: Argo Workflows é a camada neutra de triagem, D-24: Separar projeto pessoal e proposta corporativa; dado da empresa não entra no laboratório, D-27: Repositórios separados na GitHub organization open-eda-labs; dado ou código da empresa nunca entra nela, E0 Aprovação e governança, G-E0 (+6 more)

### Community 88 - "name"
Cohesion: 0.16
Nodes (15): kubernetes.io/service-account.name, apiVersion, data, kind, metadata, ConfigMap intake-flags, NetworkPolicy intake-adapter, annotations (+7 more)

### Community 89 - "volumes"
Cohesion: 0.40
Nodes (5): name, configMap, emptyDir, name, volumes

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
Cohesion: 0.17
Nodes (12): apiVersion, kind, metadata, spec, Deployment intake-adapter, app, labels, app (+4 more)

### Community 106 - "spec"
Cohesion: 0.13
Nodes (17): ports, to, podSelector, from, ports, app, spec, matchLabels (+9 more)

### Community 107 - "report.py"
Cohesion: 0.06
Nodes (97): Agreement, data_records(), _parse(), Truth, _agreement_line(), _audit_problem(), _canary_metric(), _check_retry_cases() (+89 more)

### Community 108 - "intake-adapter/main_test.go"
Cohesion: 0.11
Nodes (25): exec(), loadConfig(), main(), newHTTPServer(), run(), serve(), envOf(), freeAddr() (+17 more)

### Community 109 - "schema"
Cohesion: 0.18
Nodes (11): jobs, lint, schema, uses, runs-on, steps, timeout-minutes, run (+3 more)

### Community 110 - "test_run.py"
Cohesion: 0.14
Nodes (41): read_jsonl(), _load_done(), run_set(), client(), good(), hyp(), invoke(), _kw() (+33 more)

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

### Community 121 - "test_judge.py"
Cohesion: 0.09
Nodes (50): Handler, append_jsonl(), _line(), write_jsonl(), _categories_ok(), _check_resume(), _check_set_version(), _check_stray() (+42 more)

### Community 122 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 138 - "metrics"
Cohesion: 0.10
Nodes (31): direction, go, no_go, direction, go, no_go, op, value (+23 more)

### Community 139 - "Routes.java"
Cohesion: 0.14
Nodes (6): Endpoint GET /chaos/scenarios, Endpoint GET /health, Endpoint GET /metrics, Endpoint GET /work, Endpoint POST /chaos/scenario, Routes

### Community 140 - "pytest"
Cohesion: 0.06
Nodes (37): ChatResult, Endpoint, _int_or_none(), LLMError, run_args(), test_audit_sample_all_flag(), test_errors_go_to_stderr(), test_gen_defaults_reproduce_the_frozen_set() (+29 more)

### Community 141 - "run"
Cohesion: 0.14
Nodes (11): Task 11: Relatório (`report`) e limiares, Task 9: Juiz (`judge`) e lista para o Gemma, audit_sample(), audit_score(), canary(), gen(), judge(), main() (+3 more)

### Community 142 - "Case"
Cohesion: 0.13
Nodes (18): Task 6: Contexto e prompt `triage.v1`, build_messages(), model_output_schema(), Case, _assemble(), _base(), _failed(), _hypotheses_ok() (+10 more)

### Community 143 - "Client"
Cohesion: 0.47
Nodes (3): Client, test_cli_timeout_attempts_recorded_and_run_value_error_exits_2(), mk()

### Community 144 - "contract/__init__.py"
Cohesion: 0.13
Nodes (13): Task 2: Esqueleto do pacote e contrato pinado, _message(), recommendation_schema(), _schema(), _validate(), validate_alert_event(), validate_recommendation(), _validator() (+5 more)

### Community 145 - "demo-service/.github/workflows/ci.yml"
Cohesion: 0.13
Nodes (15): permissions, runs-on, timeout-minutes, jobs, build, lint, uses, name (+7 more)

### Community 146 - "test_gen.py"
Cohesion: 0.17
Nodes (20): Task 4: Gerador e conjunto `v1` congelado, collector, description, query_id, rules, queries, rule_id, _bytes() (+12 more)

### Community 147 - "bytes.Buffer"
Cohesion: 0.12
Nodes (9): failingWriter, shortWriter, Task 7: `internal/limits`, Semaphore, KillSwitch(), TestKillSwitch(), fillSem, flaky (+1 more)

### Community 149 - "ADR-0004: Modelo padrão do laboratório"
Cohesion: 0.33
Nodes (5): ADR-0004: Modelo padrão do laboratório, Consequências, Contexto, Decisão, Estado

### Community 150 - "Design: replay offline de P1 no `triage-eval`"
Cohesion: 0.17
Nodes (11): Abordagens consideradas, Anti-objetivos, Decidido pelo Rafa, Decidido pelo Rafa em 2026-12-08, Decisões do Claude (revisáveis pelo Rafa), Deixado ao construtor, Design: replay offline de P1 no `triage-eval`, Intenção (+3 more)

### Community 151 - "open-eda-labs.github.io/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 152 - "steps"
Cohesion: 0.18
Nodes (11): jobs, lint, test, uses, run, uses, with, runs-on (+3 more)

### Community 153 - "injection_test.go"
Cohesion: 0.38
Nodes (8): Sign(), TestDeliverSignsAndStamps(), alerta(), normalizar(), post(), TestInjection(), TestInjectionRuleNameKnownGap(), vaza()

### Community 154 - "steps"
Cohesion: 0.20
Nodes (10): schemas, runs-on, steps, timeout-minutes, name, run, uses, with (+2 more)

### Community 155 - "test_allowed_fields.py"
Cohesion: 0.38
Nodes (8): rows(), test_classes_valid(), test_no_duplicate_rows(), test_only_rule_name_is_withheld(), test_rule_name_not_sent(), test_sent_column_is_sim_or_nao(), test_table_matches_schema(), Task 1: `allowed-fields.md` no `triage-contract`

### Community 156 - "data"
Cohesion: 0.28
Nodes (8): Anti-metas, data, event, Task 7: Runner (`run`), `allowed-fields.md` no `triage-contract`, Juiz (`judge`), Objetivos, Runner (`run`)

### Community 157 - "Ensaio no NIM (2026-12-08)"
Cohesion: 0.22
Nodes (8): Casos, Comandos, Ensaio no NIM (2026-12-08), Juiz, Modelos, O que quebrou, Observações, Resultado por caso

### Community 158 - "Medição do vuln fixer (ADR-0005): última release, parent, lib e service"
Cohesion: 0.22
Nodes (8): Como foi medido, Conferência final, Ensaio do N2 (2026-11-18), Fecho, Limites desta medição, Medição do vuln fixer (ADR-0005): última release, parent, lib e service, Reexecução depois da revisão externa (2026-11-17), Segunda rodada: o serviço depois da release de parent e lib (2026-11-18)

### Community 159 - "O design"
Cohesion: 0.25
Nodes (8): Auditoria cega (`audit`), Caso e gabarito, CI, Consultas fixas, Gate de canários (`canary`), Layout do repositório, O design, Relatório (`report`)

### Community 160 - "intake-adapter.yaml"
Cohesion: 0.25
Nodes (7): ServiceAccount intake-adapter, Secret intake-adapter-argo-token, apiVersion, kind, type, apiVersion, kind

### Community 161 - "WorkflowEventBinding + WorkflowTemplate alert-triage"
Cohesion: 0.43
Nodes (7): WorkflowEventBinding + WorkflowTemplate alert-triage, D-12: Auditoria append-only desde o dia 1, fora do OTel; tracing reduzido a trace_id propagado, Passo 1: checar dedup e orçamento, Passo 2: coletar evidência por consultas read-only fixas, Passo 3: uma chamada ao modelo com saída no schema de recomendação, Passo 4: passo sem modelo valida a saída e publica pelo contrato neutro, Auditoria append-only encadeada por hash

### Community 162 - "Desenho"
Cohesion: 0.29
Nodes (7): Autenticação, Desenho, Estrutura do repositório, Fluxo de uma entrega, Limites e auditoria, Normalização do Grafana, Testes e critérios

### Community 163 - "ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento"
Cohesion: 0.29
Nodes (6): ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento, Como instalar, Consequências, Contexto, Decisão, Estado

### Community 165 - "securityContext"
Cohesion: 0.33
Nodes (6): type, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 166 - "ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5"
Cohesion: 0.33
Nodes (5): ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5, Consequências, Contexto, Decisão, Estado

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

### Community 175 - "Review Focus"
Cohesion: 0.22
Nodes (8): Global Constraints, Replay offline de P1 (`triage-eval`): plano de implementação, Review Focus, Task 10: Auditoria cega (`audit`), Task 12: Documentação, `kill-criteria.md` e ensaio no NIM, Task 3: Modelos, JSONL e registro de consultas, Task 5: Cliente da API compatível com OpenAI, Task 8: Gate de canários

### Community 179 - "ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib)"
Cohesion: 0.33
Nodes (5): ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib), Consequências, Contexto, Decisão, Estado

## Knowledge Gaps
- **45 isolated node(s):** `github.com/open-eda-labs/intake-adapter`, `triage-eval`, `labs.demo:demo-service`, `KUBECONFIG`, `KUBECONFIG` (+40 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 867 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **35 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Medição de 2026-12-08` connect `pytest` to `burstgen_test.go`, `report.py`, `grafana.go`, `Case`, `File Structure`, `.grafana`, `test_judge.py`?**
  _High betweenness centrality (0.092) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `P5 Vuln fixer Maven, PR-only` (e.g. with `Dependência #13: snakeyaml 1.33 (CVE-2022-1471)` and `Dependência #14: h2 1.4.200 (CVE-2021-42392)`) actually correct?**
  _`P5 Vuln fixer Maven, PR-only` has 8 INFERRED edges - model-reasoned connections that need verification._
- **What connects `github.com/open-eda-labs/intake-adapter`, `triage-eval`, `labs.demo:demo-service` to the rest of the system?**
  _45 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `triage-contract` be split into smaller, more focused modules?**
  _Cohesion score 0.08123904149620105 - nodes in this community are weakly interconnected._
- **Why does `P1 Replay offline` connect `PLANO_MESTRE.md` to `triage-contract`, `demo-service`, `P2 Laboratório base no notebook`, `data`, `PLANO_MESTRE.md`?**
  _High betweenness centrality (0.088) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `compute()` (e.g. with `Medição de 2026-12-08` and `Agreement`) actually correct?**
  _`compute()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `demo-service` be split into smaller, more focused modules?**
  _Cohesion score 0.13472706155632985 - nodes in this community are weakly interconnected._