# Graph Report - user  (2026-12-10)

## Corpus Check
- 26 files · ~160,643 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 3454 nodes · 7578 edges · 229 communities (185 shown, 44 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 476 edges (avg confidence: 0.89)
- Token cost: 147,452 input · 0 output

## Community Hubs (Navigation)
- triage-eval: run e canário
- triage-eval: cliente LLM
- burstgen
- server_test.go
- triage-eval: testes do juiz
- fix: laço de provas
- test_report.py
- intake-adapter: testes do servidor
- report.py
- grafana.go
- publish/notify: testes
- fix: testes
- json
- Plano Mestre e contradições
- File Structure
- triage-contract e classes de dado
- MinIO: usuários
- P5 vuln fixer e decisões
- triage-eval: triage()
- intake-adapter: testes do main
- n2-adapter
- triage-eval: auditoria cega
- audit (Go)
- jsonl.py
- RBAC vuln-fixer
- gen.py
- métricas e canários
- triage steps: testes
- n2-adapter: testes
- fix: mvn e plugin
- audit.py
- triage-eval: cliente LLM
- triage-eval: CLI
- P2/P4 lab e modelo local
- test_common.py
- scan
- contract/__init__.py
- P0/P1 e replay
- triage e2e
- dispatch Argo
- context.py e generation_schema
- Diagrama do fixer
- P3 intake e Argo
- E3 Recomendação ao plantão com feedback
- agent-workflows CI
- agent-step-images: N2
- fetch_event
- triage-contract e classes de dado
- CI genérico B
- NetworkPolicy
- release agent-step-images
- release agent-workflows
- release intake-adapter
- release lab-infra
- ADR-0006/0015 gateway
- Fechamento da PoC e gate
- intake-adapter: Deps do servidor
- lab-infra CI
- ADR-0005 regra de ouro e N2
- Diagrama dos workflows
- test_allowed_fields.py
- triage-eval CI
- Repositório central e ADRs
- gerador: testes
- CI genérico A
- prompt triage.v1
- allowed-fields.md
- NetworkPolicy portas
- demo-service README
- intake-adapter README
- poc-gate.md
- demo-service: Routes
- demo-service CI
- workflow env
- manifesto container A
- PULL_REQUEST_TEMPLATE.md
- lint reutilizável
- intake-adapter: design spec
- manifesto container B
- intake-adapter: k8s
- ADR-0012 ub-mode criteria
- burstgen
- ADR-0013/0014 alert-triage e MinIO
- E0 governança e contrato
- Runbooks de triagem
- Workflow spec
- template de issue
- intake-adapter: servidor e main
- triage-contract CI
- assertequals
- 2026-12-08-alert-triage.md
- securityContext
- demo-service: App
- Deployment intake-adapter
- RoleBinding intake-adapter
- Namespaces
- triage: leitura e escrita
- Regra latência p95
- demo-service: AppIntegrationTest
- .github CI
- intake-adapter: design e docs
- manifesto container C
- Service minio
- manifesto container D
- Ollama k8s
- ADR-0008 Executor Argo e avaliador por saida
- Pages CI
- Ensaio no NIM
- Design do replay P1
- FixtureCollector
- Regra 5xx
- Regra pool saturation
- manifesto container E
- maven-cache PVC
- Workflow templates mutex
- PROGRESS.md (lab progress log)
- manifesto container F
- Service influxdb
- Service mlflow
- triage-eval README
- Evidence e triage
- Workflow reutilizável de lint (yamllint,
- demo-dependency-down.yaml
- workflowSpec
- container
- PersistentVolumeClaim influxdb
- images
- triage-eval README
- agent-workflows CI
- demo-metric-drift.yaml
- templates
- spec
- OrgJsonTest.java
- Service grafana
- spec
- PersistentVolumeClaim grafana
- spec
- intake-adapter.yaml
- Role intake-adapter
- spec
- PersistentVolumeClaim minio
- spec
- spec
- PersistentVolumeClaim mlflow
- spec
- triage-contract/.github/workflows/ci.yml
- Medição do vuln fixer (ADR-0005): última
- test_minio_reader()
- securityContext
- maven-settings.yaml
- volumes
- spec
- volumeClaimTemplates
- securityContext
- spec
- volumes
- securityContext
- Passos
- selector
- securityContext
- spec
- securityContext
- securityContext
- securityContext
- queries
- alert-triage.yaml
- volumeClaimTemplates
- intake-adapter: design e docs
- ConfigMap grafana-datasources
- Service intake-adapter
- securityContext
- ADR-0010: CodeGraph para navegação de có
- Regras invioláveis e D0-D3
- ADR-0006/0015 gateway
- judge.v1.md
- Runbooks de triagem
- Runbook: latency
- securityContext
- templates
- vuln-fix.yaml
- parameters
- backoff
- footprint.sh
- metadata
- metadata
- metadata
- ADR-0005 regra de ouro e N2
- Runbooks de triagem
- env
- volumes
- triage steps: testes
- check-model.sh
- agent-workflows: templates
- agent-workflows: templates
- run-scenarios.sh
- Mudança de major (javax para jakarta): #
- Exige adicionar httpclient5 (dependência
- lab-infra README
- Workflows architecture diagram (dark)
- github.com/open-eda-labs/intake-adapter
- labs.demo:demo-service
- triage-eval

## God Nodes (most connected - your core abstractions)
1. `compute()` - 54 edges
2. `P5 Vuln fixer Maven, PR-only` - 41 edges
3. `triage-contract` - 38 edges
4. `make_run()` - 37 edges
5. `small_gates()` - 35 edges
6. `newEnv()` - 34 edges
7. `sample()` - 32 edges
8. `client()` - 32 edges
9. `FakeModel` - 29 edges
10. `make_run()` - 29 edges

## Surprising Connections (you probably didn't know these)
- `Decisão` --references--> `data`  [INFERRED]
  open-eda-labs.github.io/docs/adr/0009-fechamento-da-poc-escopo-e-definicoes.md → intake-adapter/internal/normalize/grafana.go
- `Campos permitidos do alerta` --references--> `data`  [INFERRED]
  triage-contract/docs/allowed-fields.md → intake-adapter/internal/normalize/grafana.go
- `Global Constraints` --references--> `data`  [INFERRED]
  triage-eval/docs/superpowers/plans/2026-12-08-triage-eval-replay.md → intake-adapter/internal/normalize/grafana.go
- `Qualidade do código (ADR-0012)` --references--> `failed()`  [INFERRED]
  open-eda-labs.github.io/docs/poc-gate.md → triage-eval/src/triage_eval/run.py
- `Task 1: `allowed-fields.md` no `triage-contract`` --references--> `data`  [INFERRED]
  triage-eval/docs/superpowers/plans/2026-12-08-triage-eval-replay.md → intake-adapter/internal/normalize/grafana.go

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **triage-eval pipeline stages** — triage_eval_docs_superpowers_plans_2026_12_08_triage_eval_replay_runner, triage_eval_docs_superpowers_plans_2026_12_08_triage_eval_replay_judge, triage_eval_docs_superpowers_plans_2026_12_08_triage_eval_replay_canary_scan, triage_eval_docs_superpowers_plans_2026_12_08_triage_eval_replay_report [EXTRACTED 0.90]
- **Five alert-type runbooks of replay set** — triage_eval_runbooks_latency, triage_eval_runbooks_error_rate, triage_eval_runbooks_pool_saturation, triage_eval_runbooks_dependency_down, triage_eval_runbooks_metric_drift [EXTRACTED 0.95]
- **Alert intake to LLM flow** — open_eda_labs_github_io_docs_architecture_workflows_grafana, open_eda_labs_github_io_docs_architecture_workflows_intake_adapter, open_eda_labs_github_io_docs_architecture_workflows_n_triage, open_eda_labs_github_io_docs_architecture_workflows_litellm [EXTRACTED 1.00]
- **Alert intake to LLM triage flow** — open_eda_labs_github_io_docs_architecture_workflows_grafana, open_eda_labs_github_io_docs_architecture_workflows_intake_adapter, open_eda_labs_github_io_docs_architecture_workflows_n_triage, open_eda_labs_github_io_docs_architecture_workflows_litellm [EXTRACTED 1.00]
- **Alert triage pipeline (intake to Slack)** — intake_adapter_readme, intake_adapter_readme_minio_store, agent_workflows_readme_alert_triage, triage_eval_readme_triage_lib [EXTRACTED 1.00]
- **Escada de autonomia (D-25): Shadow E2, Recomendar E3, Aprovar E4, Auto-executar E5** — open_eda_labs_github_io_docs_plano_mestre_e2, open_eda_labs_github_io_docs_plano_mestre_e3, open_eda_labs_github_io_docs_plano_mestre_e4, open_eda_labs_github_io_docs_plano_mestre_e5 [EXTRACTED 1.00]
- **Classes de dado D0 a D3 (D-42)** — dataclass_d0, dataclass_d1, dataclass_d2, dataclass_d3 [EXTRACTED 1.00]
- **Fix loop: bump, verify, re-scan** — open_eda_labs_github_io_docs_architecture_fixer_bump, open_eda_labs_github_io_docs_architecture_fixer_verify, open_eda_labs_github_io_docs_architecture_fixer_rescan [EXTRACTED 1.00]
- **Vuln-scan and vuln-fix pipeline** — open_eda_labs_github_io_docs_architecture_fixer_schedule, open_eda_labs_github_io_docs_architecture_fixer_scan, open_eda_labs_github_io_docs_architecture_fixer_bump, open_eda_labs_github_io_docs_architecture_fixer_verify, open_eda_labs_github_io_docs_architecture_fixer_rescan, open_eda_labs_github_io_docs_architecture_fixer_publish, open_eda_labs_github_io_docs_architecture_fixer_notify [EXTRACTED 1.00]
- **Vuln fixer pipeline: schedule to notify** — open_eda_labs_github_io_docs_architecture_fixer_schedule, open_eda_labs_github_io_docs_architecture_fixer_scan, open_eda_labs_github_io_docs_architecture_fixer_bump, open_eda_labs_github_io_docs_architecture_fixer_verify, open_eda_labs_github_io_docs_architecture_fixer_rescan, open_eda_labs_github_io_docs_architecture_fixer_publish, open_eda_labs_github_io_docs_architecture_fixer_notify [EXTRACTED 1.00]
- **LiteLLM model backends and observability** — open_eda_labs_github_io_docs_architecture_workflows_litellm, open_eda_labs_github_io_docs_architecture_workflows_vllm, open_eda_labs_github_io_docs_architecture_workflows_gemma_4_31b, open_eda_labs_github_io_docs_architecture_workflows_decision_1_1, open_eda_labs_github_io_docs_architecture_workflows_mlflow, open_eda_labs_github_io_docs_architecture_workflows_switchyard [EXTRACTED 1.00]
- **Caminho mínimo da PoC: P0, P1, P3, P5 (todo no laboratório)** — open_eda_labs_github_io_docs_plano_mestre_p0, open_eda_labs_github_io_docs_plano_mestre_p1, open_eda_labs_github_io_docs_plano_mestre_p3, open_eda_labs_github_io_docs_plano_mestre_p5 [EXTRACTED 1.00]
- **Workflow de triagem de quatro passos** — open_eda_labs_github_io_docs_plano_mestre_workflow_passo_1, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_2, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_3, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_4 [EXTRACTED 1.00]
- **ub-mode quality tools** — open_eda_labs_github_io_docs_adr_0012_ub_mode_crap_duplicacao_e_mutacao_crapper, open_eda_labs_github_io_docs_adr_0012_ub_mode_crap_duplicacao_e_mutacao_dryer, open_eda_labs_github_io_docs_adr_0012_ub_mode_crap_duplicacao_e_mutacao_mutator [EXTRACTED 1.00]
- **Vuln fixer flow (scan, fix, publish)** — open_eda_labs_github_io_docs_plano_mestre_artefato_cronworkflow_vuln_scan, open_eda_labs_github_io_docs_plano_mestre_artefato_workflowtemplate_vuln_fix, agent_workflows_readme_steps_fix, agent_workflows_readme_steps_publish, agent_workflows_readme_n2_hook [EXTRACTED 1.00]
- **ADRs que fecham a PoC** — open_eda_labs_github_io_docs_adr_0008_executor_argo_sem_ci_nativo_e_avaliador_por_saida, open_eda_labs_github_io_docs_adr_0009_fechamento_da_poc_escopo_e_definicoes, open_eda_labs_github_io_docs_poc_gate, open_eda_labs_github_io_docs_adr_0006_modelos_por_rota_no_gateway [INFERRED 0.85]
- **Decisoes de modelo e gateway** — open_eda_labs_github_io_docs_adr_0004_modelo_padrao_do_laboratorio, open_eda_labs_github_io_docs_adr_0006_modelos_por_rota_no_gateway, open_eda_labs_github_io_docs_adr_0015_upstreams_do_gateway_vllm_local_e_hospedado_pago, open_eda_labs_github_io_docs_architecture_workflows [INFERRED 0.85]
- **Guardrails do N2: recusa, verify, sem segredo** — agent_step_images_readme_diff_refusal, agent_step_images_readme_verify_gate, agent_step_images_readme_no_secret_env [INFERRED 0.85]
- **Desenho do vuln fixer** — open_eda_labs_github_io_docs_adr_0005_correcao_total_e_regra_de_ouro, open_eda_labs_github_io_docs_adr_0007_n2_dentro_do_pod_do_fix, open_eda_labs_github_io_docs_architecture_fixer, open_eda_labs_github_io_docs_adr_0005_correcao_total_e_regra_de_ouro_regra_de_ouro [INFERRED 0.85]

## Communities (229 total, 44 thin omitted)

### Community 0 - "triage-eval: run e canário"
Cohesion: 0.07
Nodes (69): collector, description, query_id, rules, queries, rule_id, Finding, _in_replay_set() (+61 more)

### Community 1 - "triage-eval: cliente LLM"
Cohesion: 0.07
Nodes (32): strict_rmtree(), ChatResult, Client, Endpoint, _int_or_none(), LLMError, make(), _raising() (+24 more)

### Community 2 - "burstgen"
Cohesion: 0.06
Nodes (44): alert, plan, Result, Respostas da revisão do construtor, defaultClient(), Config, newPlan(), p95ms() (+36 more)

### Community 3 - "server_test.go"
Cohesion: 0.13
Nodes (4): line, assina(), TestCheck(), unix()

### Community 4 - "triage-eval: testes do juiz"
Cohesion: 0.10
Nodes (40): _categories_ok(), _check_resume(), _check_set_version(), _check_stray(), _error(), judge_case(), judge_run(), _load_inputs() (+32 more)

### Community 5 - "fix: laço de provas"
Cohesion: 0.05
Nodes (39): Ensaio do N2 (2026-11-18), ref(), adopt_rest(), build_steps(), combine(), count(), culprit(), edit_parent() (+31 more)

### Community 6 - "test_report.py"
Cohesion: 0.13
Nodes (53): compute(), _judge_lines(), _metrics_lines(), render(), Report, _tail_lines(), _unmeasured(), make_run() (+45 more)

### Community 7 - "intake-adapter: testes do servidor"
Cohesion: 0.08
Nodes (58): Task 1: Esqueleto do módulo e conferência do cliente Argo, Name(), TestFakeConcorrente(), TestFakeDuplicata(), TestFakeFailNext(), TestFakeFailRate(), TestFakeFailRateZeroNeverFails(), TestName() (+50 more)

### Community 8 - "report.py"
Cohesion: 0.08
Nodes (42): Agreement, _parse(), Truth, _agreement_line(), _audit_problem(), _canary_metric(), _check_retry_cases(), _code_fix() (+34 more)

### Community 9 - "grafana.go"
Cohesion: 0.07
Nodes (38): ecma, Task 2: `internal/contract`: schema, validador e deriva, BenchmarkValidate(), compile(), engine(), TestCopyMatchesPinnedOrigin(), TestExamples(), TestPatternEnforced() (+30 more)

### Community 10 - "publish/notify: testes"
Cohesion: 0.07
Nodes (39): check_patch(), check_patches(), existing(), load_patches(), main(), pr_body(), pr_title(), service_line() (+31 more)

### Community 11 - "fix: testes"
Cohesion: 0.07
Nodes (47): release_plan(), units(), ev(), fake_trial(), mk(), trial(), git_repo(), hook() (+39 more)

### Community 12 - "json"
Cohesion: 0.09
Nodes (16): Handler, die(), post(), traceparent(), rescan(), main(), message(), main() (+8 more)

### Community 13 - "Plano Mestre e contradições"
Cohesion: 0.11
Nodes (40): Contradição 1: P0 "Roda na empresa, sem infraestrutura nova" e "conjunto guardado em repositório interno", Contradição 5: Arquitetura de referência diz executor condicional (D-18), mas D-18 foi substituída, Contradição 6: "P0 e P1 primeiro; P2 e P3 em paralelo" contra P0 depender de P2, Contradição 8: Caminho mínimo: princípios P0, P1, P3, P5; tabela sem P5, Contradição 9: Q-09 "Bloqueia P5, E4" e P6 "Condicional (Q-09, Q-02)" contra D-28, Contradição 12: Tabela de custo com trial GitLab Ultimate, variante fora do escopo desde v1.5, Contradição 13: P5 diz E4 recebe vuln fixer, mas E4 depende de G-P6, Contradição 14: CLAUDE.md do handoff dizia "export da versão 1.7"; o plano é v1.8 (+32 more)

### Community 14 - "File Structure"
Cohesion: 0.07
Nodes (31): File Structure, Task 10: `cmd/` e testes de rajada e injeção, Task 11: Imagem, CI, README e roteiro de cluster, Task 13: Fechamento, Task 3: `internal/verify`: HMAC e janela, Task 4: `internal/normalize`: Grafana para `alert-event`, Task 5: `internal/dispatch`: nome, interface, Argo e Fake, Task 6: `internal/payload`: Store (+23 more)

### Community 15 - "triage-contract e classes de dado"
Cohesion: 0.11
Nodes (36): Contradição 7: G-PoC lista quatro condições sem G-P5, que D-37 exige, docs/replay-report.md, schemas/recommendation.schema.json, D-06: Chamada direta estruturada antes de harness, com coleta determinística de evidência, D-10: Evento: envelope CloudEvents com data próprio; duplicata definida por source + id, D-11: Saída: recommendation.json validado por schema e publicado por passo sem modelo, D-13: Guardrails por arquitetura: schema rígido, lista de campos permitidos, escrita fora do agente, D-36: Um adapter por fonte no intake (Grafana, Azure Monitor, Datadog se houver), todos normalizando para CloudEvents (+28 more)

### Community 16 - "MinIO: usuários"
Cohesion: 0.05
Nodes (38): apiVersion, data, kind, metadata, command, env, image, name (+30 more)

### Community 17 - "P5 vuln fixer e decisões"
Cohesion: 0.10
Nodes (34): publish step (only step with credential, draft PR), Proposta de dependências vulneráveis do demo-service (verificada 2026-11-14 no OSV; aprovada por Rafa), Perguntas para o Rafa na proposta (8): major bump N2 ou N3; critério do re-scan; família = 1 PR; caso artificial de groupId em property; Jetty como servidor; JDK 21 ou 25; quantas falhas no gate; ordem e base, Reserva R1: kotlin-stdlib 1.4.10 (CVE-2022-24329), Reserva R2: gson 2.8.8 (CVE-2022-25647), Reserva R3: jsoup 1.14.2 (CVE-2022-36033), Reserva R4: commons-collections 3.2.1 (CVE-2015-7501), Estresse do override: BOM importado em dependencyManagement (jackson-bom, ${jackson.version}) (+26 more)

### Community 18 - "triage-eval: triage()"
Cohesion: 0.11
Nodes (18): Task 2: triage-eval expõe `triage()`, ADR-0013: WorkflowTemplate `alert-triage`: evento normalizado no MinIO, código do replay em produção e coletor falso, Consequências, Contexto, Decisão, Estado, load_prompt(), _assemble() (+10 more)

### Community 19 - "intake-adapter: testes do main"
Cohesion: 0.11
Nodes (25): exec(), loadConfig(), main(), newHTTPServer(), run(), serve(), envOf(), freeAddr() (+17 more)

### Community 20 - "n2-adapter"
Cohesion: 0.12
Nodes (3): Linha de base (Cline CLI 3.0.74, 2026-11-18), git(), open_pr()

### Community 21 - "triage-eval: auditoria cega"
Cohesion: 0.23
Nodes (30): Dívida paga (2026-12-08), Medição de 2026-12-08, sample(), score(), copy_set(), fill(), make_run(), read_rows() (+22 more)

### Community 22 - "audit (Go)"
Cohesion: 0.11
Nodes (23): failingWriter, shortWriter, writerN, Task 8: `internal/audit`, Log, hashOf(), New(), Open() (+15 more)

### Community 23 - "jsonl.py"
Cohesion: 0.11
Nodes (17): Task 7: Runner (`run`), append_jsonl(), _line(), read_jsonl(), write_jsonl(), run_args(), test_audit_sample_all_flag(), test_errors_go_to_stderr() (+9 more)

### Community 24 - "RBAC vuln-fixer"
Cohesion: 0.07
Nodes (31): kubernetes.io/service-account.name, ServiceAccount vuln-fixer-executor, Secret vuln-fixer-executor.service-account-token, Role vuln-fixer-executor, RoleBinding vuln-fixer-executor, annotations, name, apiVersion (+23 more)

### Community 25 - "gen.py"
Cohesion: 0.12
Nodes (14): _evidence(), _fill(), generate(), _hex(), _pick_insufficient(), _pick_signals(), _File, _Query (+6 more)

### Community 26 - "métricas e canários"
Cohesion: 0.10
Nodes (31): direction, go, no_go, direction, go, no_go, op, value (+23 more)

### Community 27 - "triage steps: testes"
Cohesion: 0.14
Nodes (26): message(), main(), decide(), rec_recommended(), test_decide_evidencia_fora_do_caso_vira_failed(), test_decide_json_schema(), test_decide_modelo_fora_do_ar(), test_decide_modelo_so_recebe_source_id_data_sem_rule_name() (+18 more)

### Community 28 - "n2-adapter: testes"
Cohesion: 0.09
Nodes (15): adapter(), _ev(), _Proc, test_empty_diff(), test_follow_counts_iterations_keeps_usage_and_logs_only_tools(), test_forbidden_diff_is_refused(), test_green_writes_patch_that_applies_on_the_input_repo(), test_missing_error_log_or_out_dir_is_a_usage_error() (+7 more)

### Community 29 - "fix: mvn e plugin"
Cohesion: 0.08
Nodes (21): apply(), build_all(), fail(), failure_kind(), mvn(), plugin(), _trial(), bases() (+13 more)

### Community 30 - "audit.py"
Cohesion: 0.14
Nodes (15): _cell(), data_records(), _data_rows(), _per_type(), _pool(), _records(), _refuse_all(), _review_row() (+7 more)

### Community 31 - "triage-eval: cliente LLM"
Cohesion: 0.13
Nodes (17): cases(), load(), replaced(), string_leaves(), test_event_reference_matches_alert_event(), test_every_event_type_closes_data_with_ref(), test_every_invalid_example_has_a_rule(), test_invalid_example_fails_for_the_expected_reason() (+9 more)

### Community 32 - "triage-eval: CLI"
Cohesion: 0.17
Nodes (9): audit_sample(), audit_score(), canary(), gen(), judge(), main(), report(), run() (+1 more)

### Community 33 - "P2/P4 lab e modelo local"
Cohesion: 0.11
Nodes (27): eval/toolcalling/cases/, eval/toolcalling/report.md, eval/toolcalling/run.py, eval/toolcalling/tools/, lab/argo/values.yaml, lab/footprint.md, lab/k3s/, lab/tailscale.md (+19 more)

### Community 34 - "test_common.py"
Cohesion: 0.11
Nodes (17): check_trace(), n2_versions(), recommendation(), validate(), load_events(), load_fixes(), _envs(), test_check_trace_one_trace_per_round() (+9 more)

### Community 35 - "scan"
Cohesion: 0.13
Nodes (20): events(), ev(), fake_run(), run(), osv_for(), run_scan(), go(), test_advisory_without_alias_has_no_aliases_key() (+12 more)

### Community 36 - "contract/__init__.py"
Cohesion: 0.13
Nodes (12): Task 2: Esqueleto do pacote e contrato pinado, _message(), recommendation_schema(), _schema(), _validate(), validate_recommendation(), _validator(), _cases() (+4 more)

### Community 37 - "P0/P1 e replay"
Cohesion: 0.17
Nodes (26): Contradição 2: Tabelas de etapas põem P0 e P1 na trilha Empresa, dependendo de Q-03, Q-04, Q-14, Contradição 3: G-P0 exige endpoint sancionado e autorização escrita: nunca passa, Contradição 4: P1 pede endpoint sancionado e avaliação cega e dupla; D-38 diz só Rafa, Contradição 10: Abertura de Perguntas diz que sem Q-03, Q-04, Q-14 P0 e P1 não rodam, Contradição 11: Exceção do G-PoC e R-19, R-27 tratam P1 não rodar como cenário vivo, docs/alert-inventory.md, docs/baseline-mtti.md, eval/blind-review.csv (+18 more)

### Community 38 - "triage e2e"
Cohesion: 0.16
Nodes (13): audit_lines(), env(), run_steps(), Slack, test_1_evento_invalido_para_antes_do_modelo_e_do_slack(), test_2_regra_sem_consultas_publica_failed(), test_3_modelo_fora_do_ar_ou_saida_invalida_publica_failed(), test_4_falha_do_slack_derruba_o_publish_e_audita() (+5 more)

### Community 39 - "dispatch Argo"
Cohesion: 0.10
Nodes (17): argo, wfClient, zeroSource, config, A confirmar no cluster, Ensaio em k3d (2026-12-10, sem valor de gate), Pré-requisitos, Registro dos resultados (+9 more)

### Community 40 - "context.py e generation_schema"
Cohesion: 0.13
Nodes (12): O que quebrou, build_messages(), generation_schema(), load_default_prompt(), model_output_schema(), strip_patterns(), test_generation_schema_has_no_pattern_and_accepts_the_example(), test_messages_clean() (+4 more)

### Community 41 - "Diagrama do fixer"
Cohesion: 0.14
Nodes (23): Diagrama OSV Scanner / Fixer, Argo Workflows (vuln-scan, vuln-fix), bump (versions plugin), Vuln fixer architecture diagram (dark), OSV (osv.dev), Demo repos (parent, lib, svc), Laco do fix: bump, verify, re-scan, bisect ate 3 rodadas, GitHub Packages (demo Maven) (+15 more)

### Community 42 - "P3 intake e Argo"
Cohesion: 0.12
Nodes (24): k3s, k3s, Main node (WSL2), audit/, intake-adapter/, schemas/alert-event.json, tests/burst/, tests/injection-pt/ (+16 more)

### Community 43 - "E3 Recomendação ao plantão com feedback"
Cohesion: 0.12
Nodes (24): D-07: AI Gateway: manter o princípio; na empresa começar com base_url configurável; no laboratório LiteLLM + Postgres opcional, D-09: Contrato de modelo: Chat Completions stateless, tools em JSON Schema, nomes lógicos, sem depender de tool_choice, D-25: Escada de autonomia: Shadow, Recomendar, Aprovar, Auto-executar baixo risco, E1 Plataforma mínima em ambiente não produtivo, E2 Shadow em produção, E3 Recomendação ao plantão com feedback, E5 Escala e auto-execução de baixo risco, Escada de autonomia (Shadow, Recomendar, Aprovar, Auto-executar baixo risco) (+16 more)

### Community 44 - "agent-workflows CI"
Cohesion: 0.12
Nodes (23): B, runs-on, steps, timeout-minutes, jobs, image, lint, test (+15 more)

### Community 45 - "agent-step-images: N2"
Cohesion: 0.17
Nodes (14): Linha de base: n2-adapter 179 linhas, 37 especificas do Cline, Custo de saída do harness do N2 (G-P5), Metrica G-P5: troca de harness em <=300 linhas, Troca para OpenHands, agent-step-images README, Cline CLI 3.0.74, Variaveis de ambiente do n2-adapter, Codigos de saida do n2-adapter (0,2,3,4,5,6) (+6 more)

### Community 46 - "fetch_event"
Cohesion: 0.17
Nodes (16): fetch_event(), main(), minio_reader(), read(), test_fetch_event_id_diferente(), test_fetch_event_invalido_pelo_contrato(), test_fetch_event_no_limite_de_tamanho(), test_fetch_event_ref_passa_bucket_e_chave() (+8 more)

### Community 47 - "triage-contract e classes de dado"
Cohesion: 0.17
Nodes (13): D0 operacional, D1 interno, D2 pessoal (LGPD), D3 proibido, D-15: Instruções em AGENTS.md e skills em .agents/skills/, fonte única, D-22: Lista de campos permitidos antes do primeiro prompt; Workflow recebe chave e referência, não o payload, D-42: Quatro classes de dado D0 a D3; D3 nunca sai; vale também para traces e MLflow, D-43: Controle de classe: allowlist de campos no intake e coletores, mais detector (regex ou Presidio) que mascara D2 e bloqueia D3 em texto livre (+5 more)

### Community 48 - "CI genérico B"
Cohesion: 0.10
Nodes (20): runs-on, steps, jobs, image, lint, test, uses, name (+12 more)

### Community 49 - "NetworkPolicy"
Cohesion: 0.10
Nodes (20): apiVersion, ports, to, kind, key, operator, metadata, name (+12 more)

### Community 50 - "release agent-step-images"
Cohesion: 0.10
Nodes (19): GITHUB_TOKEN, runs-on, steps, timeout-minutes, jobs, image, name, on (+11 more)

### Community 51 - "release agent-workflows"
Cohesion: 0.10
Nodes (19): GITHUB_TOKEN, runs-on, steps, timeout-minutes, jobs, image, name, on (+11 more)

### Community 52 - "release intake-adapter"
Cohesion: 0.10
Nodes (19): GITHUB_TOKEN, runs-on, steps, timeout-minutes, jobs, image, name, on (+11 more)

### Community 53 - "release lab-infra"
Cohesion: 0.10
Nodes (19): GITHUB_TOKEN, jobs, minio, runs-on, steps, timeout-minutes, name, on (+11 more)

### Community 54 - "ADR-0006/0015 gateway"
Cohesion: 0.13
Nodes (16): Classes de dado D0 a D3 (D-42), ADR-0006: Modelos por rota no gateway: Decision-1.1, Switchyard, NVIDIA NIM e vLLM, Consequências, Contexto, Decisão, Estado, Rota classify (Decision-1.1 vs Switchyard, A/B em P4), Rota fix-n2 (Gemma 4 31B no NIM) (+8 more)

### Community 55 - "Fechamento da PoC e gate"
Cohesion: 0.10
Nodes (20): ADR-0004 Modelo padrao qwen3:4b, ADR-0004: Modelo padrão do laboratório, Consequências, Contexto, Decisão, Estado, Modelo padrao qwen3:4b (Ollama), ADR-0009 Fechamento da PoC (+12 more)

### Community 57 - "intake-adapter: Deps do servidor"
Cohesion: 0.22
Nodes (7): Entry, errCode(), eventIDs(), traceparentOf(), item, request, server

### Community 58 - "lab-infra CI"
Cohesion: 0.11
Nodes (18): jobs, lint, schema, uses, name, on, pull_request, push (+10 more)

### Community 59 - "ADR-0005 regra de ouro e N2"
Cohesion: 0.14
Nodes (15): Vuln fixer (Maven, OSV-Scanner, ADR-0005), ADR-0002 Base do demo-service, 20 dependencias: 12 bumps simples e 8 que quebram, demo-service: JDK 21, sem Spring Boot, Jetty 9, ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib), Consequências, Contexto, Corrigir 100% na ultima versao publicada (re-scan limpo, build e testes verdes) (+7 more)

### Community 60 - "Diagrama dos workflows"
Cohesion: 0.16
Nodes (19): Diagrama de topologia dos workflows, Decision-1.1 (OpenRouter, A/B), Gemma 4 31B (NVIDIA NIM, fix-n2), Grafana (alert rules), Hosted APIs (D0 only), InfluxDB (metrics), intake-adapter (alert intake), LiteLLM (gateway + Postgres) (+11 more)

### Community 61 - "test_allowed_fields.py"
Cohesion: 0.15
Nodes (17): rows(), test_classes_valid(), test_no_duplicate_rows(), test_only_rule_name_is_withheld(), test_rule_name_not_sent(), test_sent_column_is_sim_or_nao(), test_table_matches_schema(), Review Focus (+9 more)

### Community 62 - "triage-eval CI"
Cohesion: 0.11
Nodes (18): jobs, lint, test, uses, name, on, pull_request, push (+10 more)

### Community 63 - "Repositório central e ADRs"
Cohesion: 0.18
Nodes (15): CLAUDE.md (instrucoes de sessao), Hardware: notebook Galaxy Book4 Ultra, desktop RTX 3060, Manutencao do grafo Graphify ao fim de tarefa, Plano Mestre (D-01 a D-44), ADR-0001 Convencao antes de configuracao, YAML, gRPC, gRPC entre servicos proprios, HTTP+JSON so nas bordas, YAML para configuracao, schemas e fixtures, ADR-0003 Repositorio central, pagina e memoria em grafo (+7 more)

### Community 64 - "gerador: testes"
Cohesion: 0.25
Nodes (15): Task 4: Gerador e conjunto `v1` congelado, validate_alert_event(), _bytes(), _gen(), test_canaries_only_in_raw(), test_counts(), test_deterministic(), test_distractor_keeps_decisive_right_cause_evidence() (+7 more)

### Community 65 - "CI genérico A"
Cohesion: 0.15
Nodes (17): runs-on, steps, timeout-minutes, jobs, image, lint, test, uses (+9 more)

### Community 66 - "prompt triage.v1"
Cohesion: 0.15
Nodes (17): Anti-metas, data, event, `allowed-fields.md` no `triage-contract`, Auditoria cega (`audit`), Caso e gabarito, CI, Consultas fixas (+9 more)

### Community 67 - "allowed-fields.md"
Cohesion: 0.13
Nodes (11): Grafana to alert-event normalization, triage-contract CHANGELOG, alert-event schema (CloudEvents envelope), recommendation schema, Campos permitidos do alerta, Data classes D0-D3 (D-42), Versionamento: tag semver vMAJOR.MINOR.PATCH; incompatível é major (D-01); 0.x minor pode quebrar; schema aceita 0.1.x, Global Constraints (+3 more)

### Community 68 - "NetworkPolicy portas"
Cohesion: 0.13
Nodes (17): ports, to, podSelector, from, ports, app, spec, matchLabels (+9 more)

### Community 69 - "demo-service README"
Cohesion: 0.15
Nodes (14): Prova verde por engano: parentVersion sem colchetes, 10 pacotes em 7 unidades para o N2 (h2, xstream, beanutils, snakeyaml, spring, configuration2, jetty), Filtro de pre-release do Maven Central (maven.version.ignore), Resultado: 16 de 26 pacotes corrigidos sem modelo, 46 advisories restantes, Medicao da segunda rodada (release simulada v1.0.1), Matriz de bumps medida, 20 de 20 batem: 12 verdes, 8 falhas, Jetty 12 javax para jakarta (+6 more)

### Community 70 - "intake-adapter README"
Cohesion: 0.18
Nodes (15): WorkflowTemplate alert-triage, intake-adapter README, Hash-chained audit log, HMAC webhook signature with timestamp window, Kill switch file, MinIO payload store (alert-payloads), lab-infra README, Gate G-P2 checklist (+7 more)

### Community 71 - "poc-gate.md"
Cohesion: 0.12
Nodes (14): Maven cache PVC with split local repository, N2 hook (n2-adapter, Cline CLI), fix step (latest release, trial loop, bisection), Workflow NetworkPolicy (egress by port only), Avanço, G-P0: preparação (versão de laboratório), G-P1: replay, G-P2: laboratório base (+6 more)

### Community 73 - "demo-service CI"
Cohesion: 0.13
Nodes (15): permissions, runs-on, timeout-minutes, jobs, build, lint, uses, name (+7 more)

### Community 74 - "workflow env"
Cohesion: 0.12
Nodes (16): steps, B, GITHUB_ACTOR, GITHUB_TOKEN, env, name, run, uses (+8 more)

### Community 75 - "manifesto container A"
Cohesion: 0.12
Nodes (16): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+8 more)

### Community 76 - "PULL_REQUEST_TEMPLATE.md"
Cohesion: 0.19
Nodes (11): Checklist de PR: Nenhum dado ou nome de empresa, nenhum segredo, Checklist de PR: Versões pinadas (D-40), Checklist de PR: Nenhuma classe D2 ou D3 em exemplos, fixtures ou logs (D-42), Convenções herdadas por todos os repositórios: issue form (tarefa), template de PR; CODEOWNERS e .editorconfig não são herdados, Regras da org (perfil): só dados sintéticos ou públicos; tudo como código; PR com agente sem merge; classes D0-D3; convenção antes de configuração, D-24: Separar projeto pessoal e proposta corporativa; dado da empresa não entra no laboratório, D-27: Repositórios separados na GitHub organization open-eda-labs; dado ou código da empresa nunca entra nela, Q-15: A empresa autoriza por escrito o reuso de artefatos do laboratório? (+3 more)

### Community 77 - "lint reutilizável"
Cohesion: 0.13
Nodes (14): jobs, yamllint, name, on, workflow_call, permissions, contents, run (+6 more)

### Community 78 - "intake-adapter: design spec"
Cohesion: 0.13
Nodes (15): Abordagens consideradas, Autenticação, Desenho, Design do intake-adapter (P3, G-P3), Estrutura do repositório, Fica para quem constrói, Fluxo de uma entrega, Intenção (+7 more)

### Community 79 - "manifesto container B"
Cohesion: 0.13
Nodes (15): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+7 more)

### Community 80 - "intake-adapter: k8s"
Cohesion: 0.16
Nodes (15): kubernetes.io/service-account.name, apiVersion, data, kind, metadata, ConfigMap intake-flags, NetworkPolicy intake-adapter, annotations (+7 more)

### Community 81 - "ADR-0012 ub-mode criteria"
Cohesion: 0.14
Nodes (13): agent-workflows README, triage-contract schema copy, ADR-0012 ub-mode criteria, ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação, Como instalar, Consequências, Contexto, crapper (CRAP per function) (+5 more)

### Community 82 - "burstgen"
Cohesion: 0.23
Nodes (12): main(), newFlags(), run(), env(), roda(), TestFlagDefaults(), TestRunErrorFromBurst(), TestRunFailuresExitOne() (+4 more)

### Community 83 - "ADR-0013/0014 alert-triage e MinIO"
Cohesion: 0.18
Nodes (12): MinIO de 1 pod para dataref (bucket alert-payloads), WorkflowTemplate alert-triage (load, collect, triage, publish), Coletor falso de fixtures; InfluxDB depois, Evento normalizado no MinIO (event-ref), ADR-0014 MinIO do codigo-fonte, ADR-0014: MinIO e mc numa imagem própria, construída do código-fonte, Alternativas descartadas, Consequências (+4 more)

### Community 84 - "E0 governança e contrato"
Cohesion: 0.16
Nodes (13): ADR unificado de E0, kill-criteria.md da Fase 2, D-01: Cobrar independência do contrato entre as peças, não do produto que executa, D-05: Argo Workflows é a camada neutra de triagem, D-33: Publicação em schema próprio e neutro; adapter Slack agora, adapter Teams (Power Automate) depois, E0 Aprovação e governança, G-E0, Q-01: A empresa já opera Argo Workflows em produção, com SSO, dono e janela de patch? (+5 more)

### Community 85 - "Runbooks de triagem"
Cohesion: 0.14
Nodes (11): Cause categories per alert type, Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: dependency_down, Sintoma, Causas prováveis e ação esperada, Como decidir (+3 more)

### Community 86 - "Workflow spec"
Cohesion: 0.15
Nodes (13): parameters, serviceAccountName, name, spec, arguments, automountServiceAccountToken, entrypoint, executor (+5 more)

### Community 87 - "template de issue"
Cohesion: 0.15
Nodes (12): description, label, placeholder, body, attributes, id, type, validations (+4 more)

### Community 88 - "intake-adapter: servidor e main"
Cohesion: 0.31
Nodes (9): benchBody(), benchHandler(), benchHandlerWith(), BenchmarkGrafana(), BenchmarkGrafanaArgoLatency(), BenchmarkGrafanaParallel(), benchPost(), sign() (+1 more)

### Community 89 - "triage-contract CI"
Cohesion: 0.15
Nodes (13): jobs, lint, schemas, uses, runs-on, steps, timeout-minutes, name (+5 more)

### Community 90 - "assertequals"
Cohesion: 0.17
Nodes (4): Resultado por pacote, Health, CommonsConfiguration2Test, JacksonDatabindTest

### Community 91 - "2026-12-08-alert-triage.md"
Cohesion: 0.18
Nodes (9): alert-triage Implementation Plan, Plano alert-triage (4 tasks), Global Constraints, intake-adapter grava evento normalizado e event-ref, Review Focus, Task 1: intake-adapter grava o evento normalizado e passa `event-ref`, Task 3: agent-workflows `steps/triage` e `workflows/alert-triage.yaml`, triage() publica no triage-eval (+1 more)

### Community 92 - "securityContext"
Cohesion: 0.17
Nodes (12): drop, command, image, securityContext, volumeMounts, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem (+4 more)

### Community 94 - "Deployment intake-adapter"
Cohesion: 0.17
Nodes (12): apiVersion, kind, metadata, spec, Deployment intake-adapter, app, labels, app (+4 more)

### Community 95 - "RoleBinding intake-adapter"
Cohesion: 0.17
Nodes (12): RoleBinding intake-adapter, apiVersion, kind, metadata, roleRef, subjects, apiGroup, kind (+4 more)

### Community 96 - "Namespaces"
Cohesion: 0.18
Nodes (11): Namespace argo, Namespace lab, pod-security.kubernetes.io/enforce, labels, name, apiVersion, kind, metadata (+3 more)

### Community 97 - "triage: leitura e escrita"
Cohesion: 0.36
Nodes (8): main(), read_json(), write_json(), test_publish_recusa_recommendation_invalida_sem_postar(), test_collect_main(), test_collect_main_evento_sem_rule_id(), test_collect_main_regra_desconhecida_e_work_padrao(), test_io_digest_canonico_e_regravacao()

### Community 98 - "Regra latência p95"
Cohesion: 0.18
Nodes (10): db, slow-query-stats, deploys, recent-deploys, loki, slow-request-logs, prometheus, http-request-rate (+2 more)

### Community 100 - ".github CI"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 101 - "intake-adapter: design e docs"
Cohesion: 0.22
Nodes (7): Global Constraints, Injection and canary test (D-44 gate), intake-adapter Implementation Plan, internal packages (contract, verify, normalize, dispatch, payload, limits, audit, server), Review Focus, intake-adapter design spec, Mixed batch response semantics (502 > 429 > 202 > 200)

### Community 102 - "manifesto container C"
Cohesion: 0.18
Nodes (11): args, env, image, livenessProbe, name, ports, readinessProbe, resources (+3 more)

### Community 103 - "Service minio"
Cohesion: 0.18
Nodes (11): Service minio, app, name, port, app, matchLabels, apiVersion, kind (+3 more)

### Community 104 - "manifesto container D"
Cohesion: 0.18
Nodes (11): command, env, image, livenessProbe, name, ports, readinessProbe, resources (+3 more)

### Community 105 - "Ollama k8s"
Cohesion: 0.18
Nodes (10): apiVersion, kind, metadata, name, namespace, name, port, protocol (+2 more)

### Community 106 - "ADR-0008 Executor Argo e avaliador por saida"
Cohesion: 0.20
Nodes (9): ADR-0008 Executor Argo e avaliador por saida, ADR-0008: Executor próprio sobre o Argo, P6 descartado, e avaliador definido pela saída do workflow, Avaliador depende da saida: PR para codigo, juiz LLM + auditoria cega para texto, Consequências, Contexto, Decisão, Estado, Executor proprio (harness) sobre Argo para todos os workflows (+1 more)

### Community 107 - "Pages CI"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 108 - "Ensaio no NIM"
Cohesion: 0.18
Nodes (10): Schema hardening after independent review, Casos, Comandos, Ensaio no NIM (2026-12-08), Judge mistral-large too slow (reasoning model), Juiz, Look-around regex rejected by NIM grammar, Modelos (+2 more)

### Community 109 - "Design do replay P1"
Cohesion: 0.18
Nodes (11): Abordagens consideradas, Anti-objetivos, Decidido pelo Rafa, Decidido pelo Rafa em 2026-12-08, Decisões do Claude (revisáveis pelo Rafa), Deixado ao construtor, Design: replay offline de P1 no `triage-eval`, Intenção (+3 more)

### Community 110 - "FixtureCollector"
Cohesion: 0.24
Nodes (6): FixtureCollector, gather(), test_fixture_collector_valor_e_padrao(), test_fixture_vazia_e_sem_resultados(), test_gather_regra_desconhecida_e_arquivo_ausente(), test_toda_regra_do_registro_tem_fixture_completa()

### Community 111 - "Regra 5xx"
Cohesion: 0.20
Nodes (9): deploys, config-changes, recent-deploys, loki, dependency-error-logs, error-stack-traces, prometheus, http-5xx-ratio (+1 more)

### Community 112 - "Regra pool saturation"
Cohesion: 0.20
Nodes (9): db, open-connections-by-client, slow-query-stats, loki, connection-timeout-logs, prometheus, hikari-active-connections, hikari-pending-threads (+1 more)

### Community 113 - "manifesto container E"
Cohesion: 0.20
Nodes (10): command, env, image, volumeMounts, name, value, valueFrom, container (+2 more)

### Community 114 - "maven-cache PVC"
Cohesion: 0.20
Nodes (9): apiVersion, kind, metadata, name, storage, requests, spec, accessModes (+1 more)

### Community 115 - "Workflow templates mutex"
Cohesion: 0.20
Nodes (10): name, templates, arguments, name, template, when, mutexes, name (+2 more)

### Community 116 - "PROGRESS.md (lab progress log)"
Cohesion: 0.24
Nodes (10): Checklist de PR: PROGRESS.md atualizado, se aplicável, Own MinIO image built from source (ADR-0014), CronWorkflow vuln-scan, PROGRESS.md (lab progress log), generation_schema without pattern (json_schema unlocked), GitHub Packages Maven auth requirement, k3d rehearsal of 2026-12-10, NIM free-tier Gemma unavailable (retry model open) (+2 more)

### Community 117 - "manifesto container F"
Cohesion: 0.20
Nodes (10): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+2 more)

### Community 118 - "Service influxdb"
Cohesion: 0.20
Nodes (10): Service influxdb, app, port, app, matchLabels, apiVersion, kind, spec (+2 more)

### Community 119 - "Service mlflow"
Cohesion: 0.20
Nodes (10): Service mlflow, app, port, app, matchLabels, apiVersion, kind, spec (+2 more)

### Community 120 - "triage-eval README"
Cohesion: 0.27
Nodes (10): G-P1 replay gate, G-P1 thresholds (useful, top3, wrong-high, insufficient, canary, latency), report compute/render, triage-eval README, Blind audit of 15 cases, D2/D3 canary gate, LLM judge with rubric, kill-criteria.md and gates/g-p1.yaml thresholds (+2 more)

### Community 121 - "Evidence e triage"
Cohesion: 0.42
Nodes (7): Evidence, answer(), call(), fake(), test_evidence_outside_registry_is_output_invalid(), test_minimal_event_and_evidence_recommend(), test_run_case_keeps_case_id_not_event_id()

### Community 122 - "Workflow reutilizável de lint (yamllint,"
Cohesion: 0.22
Nodes (8): name, on, pull_request, push, permissions, contents, branches, Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)

### Community 123 - "demo-dependency-down.yaml"
Cohesion: 0.22
Nodes (8): deploys, recent-deploys, loki, auth-failure-logs, dependency-connect-logs, prometheus, dependency-probe-success, outbound-error-ratio

### Community 124 - "workflowSpec"
Cohesion: 0.22
Nodes (9): parameters, serviceAccountName, name, value, workflowSpec, arguments, automountServiceAccountToken, entrypoint (+1 more)

### Community 125 - "container"
Cohesion: 0.22
Nodes (9): command, env, image, securityContext, volumeMounts, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem (+1 more)

### Community 126 - "PersistentVolumeClaim influxdb"
Cohesion: 0.22
Nodes (8): PersistentVolumeClaim influxdb, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 127 - "images"
Cohesion: 0.22
Nodes (8): images, digest, name, newTag, replicas, count, name, resources

### Community 128 - "triage-eval README"
Cohesion: 0.22
Nodes (8): D-20: Fixar limiares e critérios de morte antes de ligar qualquer etapa, Critérios de parada de P1 (G-P1), Em aberto para o Rafa, Entre os limiares, Limiares, Modelos, O que o veredicto olha, Open: invalid judge caps verdict at repeat

### Community 129 - "agent-workflows CI"
Cohesion: 0.25
Nodes (7): name, on, pull_request, push, permissions, contents, branches

### Community 130 - "demo-metric-drift.yaml"
Cohesion: 0.25
Nodes (7): deploys, recent-deploys, loki, metric-registration-logs, prometheus, metric-baseline-comparison, upstream-request-rate

### Community 131 - "templates"
Cohesion: 0.25
Nodes (8): tasks, parameters, mutexes, dag, name, outputs, synchronization, templates

### Community 132 - "spec"
Cohesion: 0.25
Nodes (8): metadata, name, requests, accessModes, resources, metadata, spec, volumeClaimTemplates

### Community 134 - "Service grafana"
Cohesion: 0.32
Nodes (8): metadata, Service grafana, name, namespace, metadata, apiVersion, kind, metadata

### Community 135 - "spec"
Cohesion: 0.25
Nodes (8): apiVersion, kind, metadata, spec, Deployment grafana, replicas, strategy, type

### Community 136 - "PersistentVolumeClaim grafana"
Cohesion: 0.25
Nodes (8): PersistentVolumeClaim grafana, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 137 - "spec"
Cohesion: 0.25
Nodes (8): app, labels, template, volumes, metadata, spec, name, persistentVolumeClaim

### Community 138 - "intake-adapter.yaml"
Cohesion: 0.25
Nodes (7): ServiceAccount intake-adapter, Secret intake-adapter-argo-token, apiVersion, kind, type, apiVersion, kind

### Community 139 - "Role intake-adapter"
Cohesion: 0.25
Nodes (8): Role intake-adapter, apiVersion, kind, metadata, rules, apiGroups, resources, verbs

### Community 140 - "spec"
Cohesion: 0.25
Nodes (7): apiVersion, kind, spec, Deployment minio, replicas, strategy, type

### Community 141 - "PersistentVolumeClaim minio"
Cohesion: 0.25
Nodes (8): PersistentVolumeClaim minio, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 142 - "spec"
Cohesion: 0.25
Nodes (8): app, labels, template, volumes, metadata, spec, name, persistentVolumeClaim

### Community 143 - "spec"
Cohesion: 0.25
Nodes (7): apiVersion, kind, spec, Deployment mlflow, replicas, strategy, type

### Community 144 - "PersistentVolumeClaim mlflow"
Cohesion: 0.25
Nodes (8): PersistentVolumeClaim mlflow, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 145 - "spec"
Cohesion: 0.25
Nodes (8): app, labels, template, volumes, metadata, spec, name, persistentVolumeClaim

### Community 146 - "triage-contract/.github/workflows/ci.yml"
Cohesion: 0.25
Nodes (7): name, on, pull_request, push, permissions, contents, branches

### Community 147 - "Medição do vuln fixer (ADR-0005): última"
Cohesion: 0.29
Nodes (7): Como foi medido, Conferência final, Fecho, Limites desta medição, Medição do vuln fixer (ADR-0005): última release, parent, lib e service, Reexecução depois da revisão externa (2026-11-17), Segunda rodada: o serviço depois da release de parent e lib (2026-11-18)

### Community 149 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 150 - "maven-settings.yaml"
Cohesion: 0.29
Nodes (6): apiVersion, data, settings.xml, kind, metadata, name

### Community 151 - "volumes"
Cohesion: 0.29
Nodes (7): name, claimName, volumes, configMap, emptyDir, name, persistentVolumeClaim

### Community 152 - "spec"
Cohesion: 0.29
Nodes (7): serviceAccountName, spec, automountServiceAccountToken, entrypoint, executor, volumeClaimGC, strategy

### Community 153 - "volumeClaimTemplates"
Cohesion: 0.29
Nodes (7): storage, requests, accessModes, resources, volumeClaimTemplates, metadata, spec

### Community 154 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 155 - "spec"
Cohesion: 0.29
Nodes (6): apiVersion, kind, spec, concurrencyPolicy, schedules, timezone

### Community 156 - "volumes"
Cohesion: 0.29
Nodes (7): name, claimName, configMap, emptyDir, name, persistentVolumeClaim, volumes

### Community 157 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 159 - "Passos"
Cohesion: 0.29
Nodes (7): 1. Conferir o adapter e abrir o acesso, 2. Um webhook assinado, depois o Grafana, 3. Rajada pelo port-forward, 4. Comparar o cliente, a auditoria e o Argo, 5. Derrubar uma réplica do argo-server durante a rajada, 6. Modo síncrono e `--event-async-dispatch`, Passos

### Community 160 - "selector"
Cohesion: 0.29
Nodes (7): app, port, app, matchLabels, spec, ports, selector

### Community 161 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 162 - "spec"
Cohesion: 0.29
Nodes (7): apiVersion, kind, spec, Deployment influxdb, replicas, strategy, type

### Community 163 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 164 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 165 - "securityContext"
Cohesion: 0.29
Nodes (7): type, fsGroup, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 166 - "queries"
Cohesion: 0.29
Nodes (6): collector, description, query_id, rules, queries, rule_id

### Community 167 - "alert-triage.yaml"
Cohesion: 0.33
Nodes (5): apiVersion, kind, metadata, name, metadata

### Community 168 - "volumeClaimTemplates"
Cohesion: 0.33
Nodes (6): storage, requests, accessModes, resources, volumeClaimTemplates, spec

### Community 169 - "intake-adapter: design e docs"
Cohesion: 0.33
Nodes (5): G-P3 gate (burst against real Argo), k3d rehearsal 2026-12-10 (no gate value), lab-infra manifests (make up), Adapter NetworkPolicy (app=grafana only), burst load generator (ADR-0009)

### Community 170 - "ConfigMap grafana-datasources"
Cohesion: 0.33
Nodes (5): apiVersion, data, kind, influxdb.yaml, ConfigMap grafana-datasources

### Community 171 - "Service intake-adapter"
Cohesion: 0.33
Nodes (6): Service intake-adapter, apiVersion, kind, metadata, spec, ports

### Community 172 - "securityContext"
Cohesion: 0.33
Nodes (6): type, runAsGroup, runAsNonRoot, runAsUser, seccompProfile, securityContext

### Community 173 - "ADR-0010: CodeGraph para navegação de có"
Cohesion: 0.33
Nodes (6): ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento, Como instalar, Consequências, Contexto, Decisão, Estado

### Community 174 - "Regras invioláveis e D0-D3"
Cohesion: 0.33
Nodes (6): ADR-0011 Identificadores de codigo sao D0, ADR-0011: Identificadores de código são D0; anonimizar só dado pessoal ou de cliente, Consequências, Contexto, Decisão, Estado

### Community 175 - "ADR-0006/0015 gateway"
Cohesion: 0.33
Nodes (6): ADR-0015: Upstreams do gateway: vLLM na RTX 3060, um provedor hospedado pago e a OpenRouter de reserva; o free tier do NIM sai da cadeia, Consequências, Contexto, Decisão (proposta), Estado, Não verificado em 2026-12-10

### Community 176 - "judge.v1.md"
Cohesion: 0.33
Nodes (5): canary scan / scan_run, build_messages context builder, judge_case / judge_run, run_case / run_set runner, Metric definitions (useful, cause_in_top3, wrong_high_confidence)

### Community 177 - "Runbooks de triagem"
Cohesion: 0.33
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: error_rate, Sintoma

### Community 178 - "Runbook: latency"
Cohesion: 0.33
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: latency, Sintoma

### Community 179 - "securityContext"
Cohesion: 0.40
Nodes (5): drop, securityContext, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem

### Community 180 - "templates"
Cohesion: 0.40
Nodes (5): templates, name, template, name, steps

### Community 181 - "vuln-fix.yaml"
Cohesion: 0.40
Nodes (4): apiVersion, kind, metadata, name

### Community 182 - "parameters"
Cohesion: 0.40
Nodes (5): parameters, parameters, name, arguments, inputs

### Community 183 - "backoff"
Cohesion: 0.40
Nodes (5): duration, factor, backoff, limit, retryStrategy

### Community 184 - "footprint.sh"
Cohesion: 0.50
Nodes (3): bloco(), KUBECONFIG, footprint.sh script

### Community 185 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 186 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 187 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 188 - "ADR-0005 regra de ouro e N2"
Cohesion: 0.40
Nodes (5): ADR-0007: N2 roda dentro do pod do fix, Consequências, Contexto, Decisão, Estado

### Community 189 - "Runbooks de triagem"
Cohesion: 0.40
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: metric_drift, Sintoma

### Community 190 - "env"
Cohesion: 0.50
Nodes (4): env, name, value, valueFrom

### Community 191 - "volumes"
Cohesion: 0.50
Nodes (4): volumes, configMap, name, persistentVolumeClaim

## Knowledge Gaps
- **109 isolated node(s):** `KUBECONFIG`, `KUBECONFIG`, `github.com/open-eda-labs/intake-adapter`, `labs.demo:demo-service`, `triage-eval` (+104 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1168 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **44 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Medição de 2026-12-08` connect `triage-eval: auditoria cega` to `burstgen`, `triage-eval: testes do juiz`, `fix: laço de provas`, `test_report.py`, `report.py`, `grafana.go`, `File Structure`, `ADR-0012 ub-mode criteria`, `triage-eval: triage()`, `intake-adapter: Deps do servidor`?**
  _High betweenness centrality (0.109) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `compute()` (e.g. with `Medição de 2026-12-08` and `Agreement`) actually correct?**
  _`compute()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `KUBECONFIG`, `KUBECONFIG`, `github.com/open-eda-labs/intake-adapter` to the rest of the system?**
  _109 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `triage-eval: run e canário` be split into smaller, more focused modules?**
  _Cohesion score 0.06638616175783076 - nodes in this community are weakly interconnected._
- **Why does `Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)` connect `Workflow reutilizável de lint (yamllint,` to `agent-workflows CI`, `.github CI`, `demo-service CI`, `Pages CI`, `PULL_REQUEST_TEMPLATE.md`, `lint reutilizável`, `triage-contract e classes de dado`, `CI genérico B`, `triage-contract/.github/workflows/ci.yml`, `lab-infra CI`, `triage-eval CI`?**
  _High betweenness centrality (0.069) - this node is a cross-community bridge._
- **Should `triage-eval: cliente LLM` be split into smaller, more focused modules?**
  _Cohesion score 0.06886338393187708 - nodes in this community are weakly interconnected._
- **Why does `Indice de ADRs` connect `Repositório central e ADRs` to `ADR-0008 Executor Argo e avaliador por saida`, `Regras invioláveis e D0-D3`, `ADR-0012 ub-mode criteria`, `ADR-0013/0014 alert-triage e MinIO`, `ADR-0006/0015 gateway`, `Fechamento da PoC e gate`, `ADR-0005 regra de ouro e N2`?**
  _High betweenness centrality (0.065) - this node is a cross-community bridge._