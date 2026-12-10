# Graph Report - user  (2026-12-10)

## Corpus Check
- 214 files · ~158,367 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 50 file(s) not represented in the graph (top: (none) 42, .properties 2, .jsonl 2)

## Summary
- 3281 nodes · 7549 edges · 227 communities (184 shown, 43 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 464 edges (avg confidence: 0.88)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- triage-contract
- demo-service
- P2 Laboratório base no notebook
- test_schemas.py
- PLANO_MESTRE.md
- server.go
- containers
- json
- CLAUDE.md
- judge.py
- _trial
- testing.T
- test_fix.py
- steps
- on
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
- Deps
- context.Context
- pytest
- fix.py
- n2-adapter
- report.py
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
- test_common.py
- grafana.go
- pathlib
- n2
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
- parametrize
- release_plan
- audit.py
- contract/__init__.py
- QueryRegistry
- maven-cache.yaml
- main
- Design: replay offline de P1 no `triage-eval`
- D-27: Repositórios separados na GitHub organization open-eda-labs; dado ou código da empresa nunca entra nela
- steps
- spec
- steps
- ADR-0004: Modelo padrão do laboratório
- mvn
- Ensaio no NIM (2026-12-08)
- Medição do vuln fixer (ADR-0005): última release, parent, lib e service
- steps
- intake-adapter.yaml
- steps
- benchHandlerWith
- ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento
- dispatch_test.go
- securityContext
- Path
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
- test_gen.py
- App.java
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
- Review Focus
- test_context.py
- Gate da PoC (Fase 1)
- contract.go
- open-eda-labs.github.io/.github/workflows/ci.yml
- ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5
- OrgJsonTest.java
- test_allowed_fields.py
- ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib)
- yaml
- Semaphore
- ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação
- env
- triage-eval/queries.yaml
- on
- on
- on
- .scenarioName
- on
- on
- on
- on

## God Nodes (most connected - your core abstractions)
1. `P5 Vuln fixer Maven, PR-only` - 56 edges
2. `compute()` - 54 edges
3. `demo-service` - 51 edges
4. `triage-contract` - 42 edges
5. `make_run()` - 37 edges
6. `client()` - 35 edges
7. `small_gates()` - 35 edges
8. `newEnv()` - 34 edges
9. `Client` - 33 edges
10. `P3 Intake e Workflow de 4 passos` - 33 edges

## Surprising Connections (you probably didn't know these)
- `Qualidade do código (ADR-0012)` --references--> `failed()`  [INFERRED]
  open-eda-labs.github.io/docs/poc-gate.md → triage-eval/src/triage_eval/run.py
- `Decisão` --references--> `data`  [INFERRED]
  open-eda-labs.github.io/docs/adr/0009-fechamento-da-poc-escopo-e-definicoes.md → intake-adapter/internal/normalize/grafana.go
- `Campos permitidos do alerta` --references--> `data`  [INFERRED]
  triage-contract/docs/allowed-fields.md → intake-adapter/internal/normalize/grafana.go
- `Global Constraints` --references--> `data`  [INFERRED]
  triage-eval/docs/superpowers/plans/2026-12-08-triage-eval-replay.md → intake-adapter/internal/normalize/grafana.go
- `Task 2: triage-eval expõe `triage()`` --references--> `load_prompt()`  [INFERRED]
  agent-workflows/docs/superpowers/plans/2026-12-08-alert-triage.md → triage-eval/src/triage_eval/context.py

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Escada de autonomia (D-25): Shadow E2, Recomendar E3, Aprovar E4, Auto-executar E5** — open_eda_labs_github_io_docs_plano_mestre_e2, open_eda_labs_github_io_docs_plano_mestre_e3, open_eda_labs_github_io_docs_plano_mestre_e4, open_eda_labs_github_io_docs_plano_mestre_e5 [EXTRACTED 1.00]
- **Classes de dado D0 a D3 (D-42)** — dataclass_d0, dataclass_d1, dataclass_d2, dataclass_d3 [EXTRACTED 1.00]
- **Caminho mínimo da PoC: P0, P1, P3, P5 (todo no laboratório)** — open_eda_labs_github_io_docs_plano_mestre_p0, open_eda_labs_github_io_docs_plano_mestre_p1, open_eda_labs_github_io_docs_plano_mestre_p3, open_eda_labs_github_io_docs_plano_mestre_p5 [EXTRACTED 1.00]
- **Workflow de triagem de quatro passos** — open_eda_labs_github_io_docs_plano_mestre_workflow_passo_1, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_2, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_3, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_4 [EXTRACTED 1.00]

## Communities (227 total, 43 thin omitted)

### Community 0 - "triage-contract"
Cohesion: 0.06
Nodes (56): D0 operacional, D1 interno, D2 pessoal (LGPD), D3 proibido, Checklist de PR: Nenhuma classe D2 ou D3 em exemplos, fixtures ou logs (D-42), N3: sem versão corrigida na mesma linha (backport); fora de P5, YAML como formato de configuração, schemas e fixtures (JSON Schema escrito em YAML), passo de publicação sem modelo (+48 more)

### Community 1 - "demo-service"
Cohesion: 0.10
Nodes (56): Custo de saída do harness do N2 (G-P5), Troca para OpenHands, Aviso: dependências vulneráveis de propósito; não corrigir fora do pipeline do vuln fixer; ignorar Dependabot e alertas do GitHub, Matriz de bumps medida em 2026-11-15: 20 de 20 batem com a proposta (12 verdes, 8 falhas), Dependência #1: log4j-core (+ log4j-api) 2.14.1 (CVE-2021-44228), Dependência #2: commons-text 1.9 (CVE-2022-42889), Dependência #3: guava 31.1-jre (CVE-2023-2976), Dependência #4: commons-io 2.6 (CVE-2021-29425) (+48 more)

### Community 3 - "P2 Laboratório base no notebook"
Cohesion: 0.08
Nodes (39): name, permissions, contents, gRPC entre serviços próprios; HTTP+JSON só nas bordas externas, eval/toolcalling/cases/, eval/toolcalling/report.md, eval/toolcalling/run.py, eval/toolcalling/tools/ (+31 more)

### Community 4 - "test_schemas.py"
Cohesion: 0.13
Nodes (17): cases(), load(), replaced(), string_leaves(), test_event_reference_matches_alert_event(), test_every_event_type_closes_data_with_ref(), test_every_invalid_example_has_a_rule(), test_invalid_example_fails_for_the_expected_reason() (+9 more)

### Community 5 - "PLANO_MESTRE.md"
Cohesion: 0.06
Nodes (72): Cenários de falha (latência, erro, OOM simulado com teto de 16 MB) em scenarios.yaml e chaos/run-scenarios.sh, demo-service como alvo da injeção de falhas do replay (cenários em chaos/), Contradição 1: P0 "Roda na empresa, sem infraestrutura nova" e "conjunto guardado em repositório interno", Contradição 2: Tabelas de etapas põem P0 e P1 na trilha Empresa, dependendo de Q-03, Q-04, Q-14, Contradição 3: G-P0 exige endpoint sancionado e autorização escrita: nunca passa, Contradição 4: P1 pede endpoint sancionado e avaliação cega e dupla; D-38 diz só Rafa, Contradição 6: "P0 e P1 primeiro; P2 e P3 em paralelo" contra P0 depender de P2, Contradição 7: G-PoC lista quatro condições sem G-P5, que D-37 exige (+64 more)

### Community 6 - "server.go"
Cohesion: 0.13
Nodes (5): line, alert, assina(), TestCheck(), unix()

### Community 7 - "containers"
Cohesion: 0.05
Nodes (38): apiVersion, data, kind, metadata, command, env, image, name (+30 more)

### Community 8 - "json"
Cohesion: 0.23
Nodes (30): Dívida paga (2026-12-08), Medição de 2026-12-08, sample(), score(), copy_set(), fill(), make_run(), read_rows() (+22 more)

### Community 9 - "CLAUDE.md"
Cohesion: 0.16
Nodes (19): Perguntas para o Rafa na proposta (8): major bump N2 ou N3; critério do re-scan; família = 1 PR; caso artificial de groupId em property; Jetty como servidor; JDK 21 ou 25; quantas falhas no gate; ordem e base, ADR-0001: Convenção antes de configuração; YAML; gRPC entre serviços próprios, D-45 (a registrar no doc vivo): convenção antes de configuração, YAML, gRPC entre serviços próprios, ADR-0002: Base do demo-service e regras da medição de P5, Em aberto: o re-scan do PR zera só o advisory alvo ou todos os do pacote? (decidir antes de P5 N1), ADR-0003: Repositório central, página do projeto e memória em grafo, Pendente: pacote e versão do Graphify, diretório do grafo, quem o atualiza (sessão de agente ou CI), Convenção de ADR: NNNN-titulo-curto.md, seções Estado, Contexto, Decisão, Consequências; decisão substituída muda Estado (+11 more)

### Community 10 - "judge.py"
Cohesion: 0.12
Nodes (22): append_jsonl(), _line(), write_jsonl(), _categories_ok(), _check_resume(), _check_set_version(), _check_stray(), _error() (+14 more)

### Community 11 - "_trial"
Cohesion: 0.26
Nodes (8): rescan(), _trial(), bases(), stub_build(), test_trial_full_round_edits_parent_then_lib_then_service_with_patches(), test_trial_red_build_stops_at_the_repo_that_broke(), test_trial_release_round_runs_only_the_plan_edits(), test_trial_without_keep_drops_the_dir()

### Community 12 - "testing.T"
Cohesion: 0.11
Nodes (49): NewDailyCap(), NewSemaphore(), TestDailyCap(), TestDailyCapConcorrente(), TestDailyCapDiaUTC(), TestSemaphore(), TestSemaphoreConcorrente(), TestSemaphoreReleaseSolto() (+41 more)

### Community 13 - "test_fix.py"
Cohesion: 0.13
Nodes (31): fake_trial(), mk(), trial(), git_repo(), hook(), levels(), run_main(), sh() (+23 more)

### Community 14 - "steps"
Cohesion: 0.08
Nodes (26): permissions, runs-on, steps, timeout-minutes, B, GITHUB_ACTOR, GITHUB_TOKEN, jobs (+18 more)

### Community 16 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 18 - "Client"
Cohesion: 0.14
Nodes (11): Client, Endpoint, test_from_env(), test_from_env_vazio(), answer(), call(), fake(), test_evidence_outside_registry_is_output_invalid() (+3 more)

### Community 20 - "test_triage_steps.py"
Cohesion: 0.08
Nodes (44): fetch_event(), main(), minio_reader(), read(), message(), main(), decide(), load_env() (+36 more)

### Community 21 - "test_triage_e2e.py"
Cohesion: 0.16
Nodes (14): audit_lines(), env(), run_steps(), Slack, test_1_evento_invalido_para_antes_do_modelo_e_do_slack(), test_2_regra_sem_consultas_publica_failed(), test_3_modelo_fora_do_ar_ou_saida_invalida_publica_failed(), test_4_falha_do_slack_derruba_o_publish_e_audita() (+6 more)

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
Cohesion: 0.09
Nodes (35): name, permissions, contents, audit/, intake-adapter/, tests/burst/, tests/injection-pt/, WorkflowEventBinding + WorkflowTemplate alert-triage (+27 more)

### Community 29 - "agent-step-images/.github/workflows/ci.yml"
Cohesion: 0.15
Nodes (17): runs-on, steps, timeout-minutes, jobs, image, lint, test, uses (+9 more)

### Community 30 - "agent-workflows/.github/workflows/ci.yml"
Cohesion: 0.12
Nodes (23): B, runs-on, steps, timeout-minutes, jobs, image, lint, test (+15 more)

### Community 31 - "P6 Executor CI nativo atrás do contrato"
Cohesion: 0.12
Nodes (28): Contradição 5: Arquitetura de referência diz executor condicional (D-18), mas D-18 foi substituída, Contradição 9: Q-09 "Bloqueia P5, E4" e P6 "Condicional (Q-09, Q-02)" contra D-28, Contradição 13: P5 diz E4 recebe vuln fixer, mas E4 depende de G-P6, docs/executor-comparison.md, drivers/gh-aw/, D-08: Três caminhos de consumo de IA: IDE ao gateway, chamada direta, harness headless PR-only, D-18: Fase 1 enxuta: caminho mínimo P0 → P1 → P3; P4 a P6 condicionais; LoRA só braço opcional de P4, D-19: Executor de CI nativo é escolhido pelo SCM da empresa (+20 more)

### Community 32 - "Deps"
Cohesion: 0.18
Nodes (9): Entry, EventKey(), TestEventKey(), errCode(), eventIDs(), traceparentOf(), item, request (+1 more)

### Community 33 - "context.Context"
Cohesion: 0.07
Nodes (23): plan, Result, Respostas da revisão do construtor, Config, newPlan(), redeliveries(), shuffledSeq(), Sign() (+15 more)

### Community 34 - "pytest"
Cohesion: 0.07
Nodes (36): strict_rmtree(), Task 7: Runner (`run`), ChatResult, _int_or_none(), LLMError, run_args(), test_audit_sample_all_flag(), test_errors_go_to_stderr() (+28 more)

### Community 35 - "fix.py"
Cohesion: 0.08
Nodes (25): ref(), build_steps(), edit_parent(), event_doc(), latest_tag(), num(), own_version(), package_row() (+17 more)

### Community 37 - "report.py"
Cohesion: 0.10
Nodes (31): Agreement, _agreement_line(), _canary_metric(), _Ctx, _Entry, _final(), _fmt(), _G (+23 more)

### Community 38 - "maven-settings.yaml"
Cohesion: 0.29
Nodes (6): apiVersion, data, settings.xml, kind, metadata, name

### Community 39 - "Design do intake-adapter (P3, G-P3)"
Cohesion: 0.12
Nodes (16): Abordagens consideradas, Anti-metas, Autenticação, Desenho, Design do intake-adapter (P3, G-P3), Estrutura do repositório, Fica para quem constrói, Fluxo de uma entrega (+8 more)

### Community 40 - "audit_test.go"
Cohesion: 0.10
Nodes (27): failingWriter, shortWriter, writerN, Task 10: `cmd/` e testes de rajada e injeção, hashOf(), Open(), entry(), TestClose() (+19 more)

### Community 41 - "pathlib"
Cohesion: 0.09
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
Cohesion: 0.07
Nodes (39): check_patch(), check_patches(), existing(), git(), load_patches(), main(), open_pr(), pr_body() (+31 more)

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
Cohesion: 0.16
Nodes (9): adapter(), test_empty_diff(), test_forbidden_diff_is_refused(), test_green_writes_patch_that_applies_on_the_input_repo(), test_prompt_carries_the_log_and_the_agent_gets_no_secret(), test_real_cline_against_fake_model(), test_red_verify_writes_nothing(), test_step_limit_and_timeout_stop_the_harness() (+1 more)

### Community 74 - "vuln-fix.yaml"
Cohesion: 0.40
Nodes (4): apiVersion, kind, metadata, name

### Community 75 - "templates"
Cohesion: 0.20
Nodes (10): name, templates, arguments, name, template, when, mutexes, name (+2 more)

### Community 76 - "test_common.py"
Cohesion: 0.10
Nodes (18): check_trace(), n2_versions(), recommendation(), validate(), load_events(), load_fixes(), collector_failed(), _envs() (+10 more)

### Community 77 - "grafana.go"
Cohesion: 0.12
Nodes (29): BenchmarkFromGrafana(), FromGrafana(), Alert, observed(), parseWebhook(), fixture(), one(), opts() (+21 more)

### Community 78 - "pathlib"
Cohesion: 0.11
Nodes (15): die(), post(), traceparent(), main(), message(), main(), prepare(), scan() (+7 more)

### Community 79 - "n2"
Cohesion: 0.20
Nodes (6): world(), Ensaio do N2 (2026-11-18), n2(), test_n2_skips_a_green_proof(), test_n2_without_dir_or_hook_keeps_the_red_proof(), test_trial_pins_the_exact_parent_it_just_installed()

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
Cohesion: 0.21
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
Cohesion: 0.18
Nodes (13): runs-on, steps, jobs, image, lint, test, uses, run (+5 more)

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
Cohesion: 0.18
Nodes (45): compute(), make_run(), _pair(), row(), small_gates(), test_audit_must_match_runs_in_key_and_in_csv(), test_canary_fails_everything(), test_canary_only_in_retry() (+37 more)

### Community 108 - "intake-adapter/main_test.go"
Cohesion: 0.12
Nodes (24): exec(), loadConfig(), main(), run(), envOf(), freeAddr(), mac(), minimal() (+16 more)

### Community 109 - "schema"
Cohesion: 0.18
Nodes (11): jobs, lint, schema, uses, runs-on, steps, timeout-minutes, run (+3 more)

### Community 110 - "test_run.py"
Cohesion: 0.07
Nodes (65): Handler, Finding, _in_replay_set(), refuse_replay_set(), scan(), scan_run(), write_findings(), validate_recommendation() (+57 more)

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
Cohesion: 0.17
Nodes (13): FixtureCollector, gather(), main(), read_json(), write_json(), test_collect_main(), test_collect_main_evento_sem_rule_id(), test_collect_main_regra_desconhecida_e_work_padrao() (+5 more)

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
Cohesion: 0.21
Nodes (29): judge_case(), answer(), judged(), mk(), pick(), reply(), result(), seq() (+21 more)

### Community 122 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 123 - "burstgen_test.go"
Cohesion: 0.16
Nodes (23): defaultClient(), p95ms(), Run(), base(), deliverCom(), servidor(), TestDefaultClient(), TestDeliverBadURL() (+15 more)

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
Cohesion: 0.15
Nodes (11): audit_sample(), audit_score(), canary(), gen(), judge(), main(), report(), run() (+3 more)

### Community 142 - "QueryRegistry"
Cohesion: 0.07
Nodes (31): alert-triage Implementation Plan, Global Constraints, Review Focus, Task 1: intake-adapter grava o evento normalizado e passa `event-ref`, Task 2: triage-eval expõe `triage()`, Task 3: agent-workflows `steps/triage` e `workflows/alert-triage.yaml`, Collector, decide() (+23 more)

### Community 143 - "parametrize"
Cohesion: 0.18
Nodes (8): apply(), build_all(), fail(), failure_kind(), test_fail_drops_the_dir_unless_kept_and_keeps_the_end_of_the_log(), test_failure_kind(), test_pre_release_is_ignored(), test_release_is_kept()

### Community 144 - "release_plan"
Cohesion: 0.31
Nodes (8): release_plan(), poms(), test_release_plan_lib_already_on_parent_tag_does_not_block_service(), test_release_plan_lib_behind_parent_goes_first(), test_release_plan_nothing_new(), test_release_plan_only_what_is_newer(), test_release_plan_returns_the_exact_versions_the_pr_cites(), test_release_plan_service_follows_new_tags()

### Community 145 - "audit.py"
Cohesion: 0.12
Nodes (15): _cell(), data_records(), _data_rows(), _parse(), _per_type(), _pool(), _records(), _refuse_all() (+7 more)

### Community 146 - "contract/__init__.py"
Cohesion: 0.18
Nodes (7): _message(), recommendation_schema(), _schema(), _validate(), validate_alert_event(), _validator(), test_schema_version_matches_contract()

### Community 147 - "QueryRegistry"
Cohesion: 0.12
Nodes (14): _evidence(), _fill(), generate(), _hex(), _pick_insufficient(), _pick_signals(), _File, _Query (+6 more)

### Community 148 - "maven-cache.yaml"
Cohesion: 0.20
Nodes (9): apiVersion, kind, metadata, name, storage, requests, spec, accessModes (+1 more)

### Community 149 - "main"
Cohesion: 0.11
Nodes (15): adopt_rest(), combine(), count(), culprit(), main(), pin_to_scan(), residual(), solo() (+7 more)

### Community 150 - "Design: replay offline de P1 no `triage-eval`"
Cohesion: 0.17
Nodes (11): Abordagens consideradas, Anti-objetivos, Decidido pelo Rafa, Decidido pelo Rafa em 2026-12-08, Decisões do Claude (revisáveis pelo Rafa), Deixado ao construtor, Design: replay offline de P1 no `triage-eval`, Intenção (+3 more)

### Community 151 - "D-27: Repositórios separados na GitHub organization open-eda-labs; dado ou código da empresa nunca entra nela"
Cohesion: 0.05
Nodes (37): name, permissions, contents, name, permissions, contents, Contenção do demo-service: escuta só 127.0.0.1; /chaos/* exige JWT HS256 (503 sem segredo); sem entrada HTTP crua em API vulnerável; NetworkPolicy de egress; container sem root, Checklist de PR: Nenhum dado ou nome de empresa, nenhum segredo (+29 more)

### Community 152 - "steps"
Cohesion: 0.18
Nodes (11): jobs, lint, test, uses, run, uses, with, runs-on (+3 more)

### Community 153 - "spec"
Cohesion: 0.15
Nodes (13): parameters, serviceAccountName, name, spec, arguments, automountServiceAccountToken, entrypoint, executor (+5 more)

### Community 154 - "steps"
Cohesion: 0.15
Nodes (13): jobs, lint, schemas, uses, runs-on, steps, timeout-minutes, name (+5 more)

### Community 155 - "ADR-0004: Modelo padrão do laboratório"
Cohesion: 0.33
Nodes (5): ADR-0004: Modelo padrão do laboratório, Consequências, Contexto, Decisão, Estado

### Community 156 - "mvn"
Cohesion: 0.20
Nodes (6): local_repo(), mvn(), test_mvn_does_not_retry_a_real_build_failure_or_a_timeout(), test_mvn_retries_central_429_then_succeeds(), test_mvn_runs_in_cwd_capturing_text_and_does_not_retry_a_green_log(), test_mvn_waits_longer_after_each_infra_failure()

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

### Community 162 - "benchHandlerWith"
Cohesion: 0.26
Nodes (10): newHTTPServer(), serve(), TestNewHTTPServer(), benchBody(), benchHandler(), benchHandlerWith(), BenchmarkGrafana(), BenchmarkGrafanaArgoLatency() (+2 more)

### Community 163 - "ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento"
Cohesion: 0.29
Nodes (6): ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento, Como instalar, Consequências, Contexto, Decisão, Estado

### Community 164 - "dispatch_test.go"
Cohesion: 0.08
Nodes (21): argo, wfClient, zeroSource, config, A confirmar no cluster, Ensaio em k3d (2026-12-10, sem valor de gate), Pré-requisitos, Registro dos resultados (+13 more)

### Community 165 - "securityContext"
Cohesion: 0.33
Nodes (6): type, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 166 - "Path"
Cohesion: 0.17
Nodes (14): _audit_problem(), _check_retry_cases(), _judge_problem(), _key(), _key_target(), _labels(), _load(), _load_runs() (+6 more)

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

### Community 179 - "test_gen.py"
Cohesion: 0.29
Nodes (14): Task 4: Gerador e conjunto `v1` congelado, _bytes(), _gen(), test_canaries_only_in_raw(), test_counts(), test_deterministic(), test_distractor_keeps_decisive_right_cause_evidence(), test_events_valid() (+6 more)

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
Nodes (31): File Structure, Global Constraints, intake-adapter Implementation Plan, Review Focus, Task 11: Imagem, CI, README e roteiro de cluster, Task 12: Manifestos no `lab-infra` (repositório separado), Task 13: Fechamento, Task 1: Esqueleto do módulo e conferência do cliente Argo (+23 more)

### Community 190 - "data"
Cohesion: 0.16
Nodes (14): data, event, `allowed-fields.md` no `triage-contract`, Auditoria cega (`audit`), Caso e gabarito, CI, Consultas fixas, Gate de canários (`canary`) (+6 more)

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

### Community 200 - "Review Focus"
Cohesion: 0.18
Nodes (10): Global Constraints, Replay offline de P1 (`triage-eval`): plano de implementação, Review Focus, Task 10: Auditoria cega (`audit`), Task 11: Relatório (`report`) e limiares, Task 12: Documentação, `kill-criteria.md` e ensaio no NIM, Task 3: Modelos, JSONL e registro de consultas, Task 5: Cliente da API compatível com OpenAI (+2 more)

### Community 201 - "test_context.py"
Cohesion: 0.15
Nodes (8): Task 6: Contexto e prompt `triage.v1`, model_output_schema(), test_drop_lookaround(), test_generation_schema_has_no_lookaround_and_accepts_the_example(), test_messages_clean(), test_no_think(), test_schema_accepts_example_and_rejects_extra(), test_user_message_is_sorted_and_keeps_accents()

### Community 202 - "Gate da PoC (Fase 1)"
Cohesion: 0.25
Nodes (8): Avanço, G-P0: preparação (versão de laboratório), G-P1: replay, G-P2: laboratório base, G-P3: intake e triagem, G-P5: vuln fixer, Gate da PoC (Fase 1), Qualidade do código (ADR-0012)

### Community 203 - "contract.go"
Cohesion: 0.17
Nodes (3): ecma, compile(), engine()

### Community 204 - "open-eda-labs.github.io/.github/workflows/ci.yml"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 205 - "ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5"
Cohesion: 0.33
Nodes (5): ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5, Consequências, Contexto, Decisão, Estado

### Community 208 - "test_allowed_fields.py"
Cohesion: 0.38
Nodes (8): rows(), test_classes_valid(), test_no_duplicate_rows(), test_only_rule_name_is_withheld(), test_rule_name_not_sent(), test_sent_column_is_sim_or_nao(), test_table_matches_schema(), Task 1: `allowed-fields.md` no `triage-contract`

### Community 209 - "ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib)"
Cohesion: 0.33
Nodes (5): ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib), Consequências, Contexto, Decisão, Estado

### Community 210 - "yaml"
Cohesion: 0.36
Nodes (5): Task 2: Esqueleto do pacote e contrato pinado, _cases(), test_examples(), test_messages_do_not_echo_values(), test_pin_matches_copy()

### Community 211 - "Semaphore"
Cohesion: 0.29
Nodes (5): Task 7: `internal/limits`, Semaphore, KillSwitch(), TestKillSwitch(), fillSem

### Community 212 - "ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação"
Cohesion: 0.29
Nodes (6): ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação, Como instalar, Consequências, Contexto, Decisão, Estado

### Community 213 - "env"
Cohesion: 0.50
Nodes (4): env, name, value, valueFrom

### Community 214 - "triage-eval/queries.yaml"
Cohesion: 0.29
Nodes (6): collector, description, query_id, rules, queries, rule_id

### Community 215 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 216 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 217 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 219 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 220 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 221 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

### Community 222 - "on"
Cohesion: 0.50
Nodes (4): on, pull_request, push, branches

## Knowledge Gaps
- **45 isolated node(s):** `github.com/open-eda-labs/intake-adapter`, `triage-eval`, `labs.demo:demo-service`, `KUBECONFIG`, `KUBECONFIG` (+40 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1102 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **43 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Medição de 2026-12-08` connect `json` to `Deps`, `report.py`, `judge.py`, `test_report.py`, `grafana.go`, `QueryRegistry`, `ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação`, `burstgen_test.go`, `File Structure`?**
  _High betweenness centrality (0.111) - this node is a cross-community bridge._
- **Are the 8 inferred relationships involving `P5 Vuln fixer Maven, PR-only` (e.g. with `Dependência #13: snakeyaml 1.33 (CVE-2022-1471)` and `Dependência #14: h2 1.4.200 (CVE-2021-42392)`) actually correct?**
  _`P5 Vuln fixer Maven, PR-only` has 8 INFERRED edges - model-reasoned connections that need verification._
- **What connects `github.com/open-eda-labs/intake-adapter`, `triage-eval`, `labs.demo:demo-service` to the rest of the system?**
  _45 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `triage-contract` be split into smaller, more focused modules?**
  _Cohesion score 0.06034801925212884 - nodes in this community are weakly interconnected._
- **Why does `data` connect `data` to `Design do intake-adapter (P3, G-P3)`, `Review Focus`, `ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5`, `grafana.go`, `test_allowed_fields.py`, `P3 Intake e Workflow de 4 passos`?**
  _High betweenness centrality (0.073) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `compute()` (e.g. with `Medição de 2026-12-08` and `Agreement`) actually correct?**
  _`compute()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `demo-service` be split into smaller, more focused modules?**
  _Cohesion score 0.09661016949152543 - nodes in this community are weakly interconnected._