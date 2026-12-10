# Graph Report - user  (2026-12-10)

## Corpus Check
- 203 files · ~159,855 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 3433 nodes · 7711 edges · 218 communities (182 shown, 36 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 548 edges (avg confidence: 0.9)
- Token cost: 804,073 input · 0 output

## Community Hubs (Navigation)
- triage-eval: relatório
- triage-eval: run e canário
- triage-eval: cliente LLM
- publish e common
- fix: laço de provas
- triage-contract e classes de dado
- intake-adapter: testes do servidor
- intake-adapter: servidor e main
- Plano Mestre e contradições
- fix: testes
- burstgen
- triage-eval: juiz e modelos
- intake-adapter: contrato e plano
- publish/notify: testes
- P5 vuln fixer e decisões
- scan
- MinIO: usuários
- triage-eval: testes do juiz
- audit (Go)
- dispatch Argo
- triage steps: testes
- triage-eval: auditoria cega
- Fechamento da PoC e gate
- P0/P1 e replay
- n2-adapter
- triage-eval: triage()
- triage-eval: CLI
- P2/P4 lab e modelo local
- RBAC vuln-fixer
- intake-adapter: testes do main
- intake-adapter: Deps do servidor
- métricas e canários
- agent-workflows CI
- normalize Grafana
- P3 intake e Argo
- triage-contract: testes de schema
- Dispatcher e Store
- n2-adapter: testes
- triage e2e
- QueryRegistry e gerador
- contrato Python
- context.py e generation_schema
- Diagrama do fixer
- triage: leitura e escrita
- intake-adapter: design e docs
- ADR-0005 regra de ouro e N2
- agent-workflows: templates
- agent-step-images: N2
- fetch_event
- NetworkPolicy
- release agent-step-images
- release agent-workflows
- release intake-adapter
- release lab-infra
- E0 governança e contrato
- fix: trial e bases
- fix: mvn e plugin
- lab-infra CI
- Diagrama dos workflows
- Design do replay P1
- Runbooks de triagem
- triage-eval CI
- burst CLI
- Repositório central e ADRs
- ADR-0006/0015 gateway
- CI genérico A
- prompt triage.v1
- NetworkPolicy portas
- jsonl e modelos
- Evidence e triage
- demo-service: Routes
- demo-service CI
- workflow env
- Roteiro G-P3
- manifesto container A
- gerador: testes
- lint reutilizável
- manifesto container B
- intake-adapter: k8s
- ADR-0013/0014 alert-triage e MinIO
- intake-adapter: design spec
- lab-infra README
- triage-eval: testes da CLI
- Workflow spec
- testes de injeção
- template de issue
- CI genérico B
- Ensaio no NIM
- triage-eval README
- triage-contract CI
- demo-service README
- demo-service: testes por pacote
- securityContext
- demo-service: App
- Deployment intake-adapter
- RoleBinding intake-adapter
- Namespaces
- Regras invioláveis e D0-D3
- Regra latência p95
- demo-service: AppIntegrationTest
- .github CI
- manifesto container C
- Service minio
- manifesto container D
- Ollama k8s
- ADR-0012 ub-mode
- Kill criteria G-P1
- Pages CI
- Medição do fix
- Regra 5xx
- Regra pool saturation
- manifesto container E
- maven-cache PVC
- Workflow templates mutex
- benchmarks do servidor
- manifesto container F
- Service influxdb
- Service mlflow
- test_allowed_fields.py
- Workflow reutilizável de lint (yamllint,
- FixtureCollector
- demo-dependency-down.yaml
- workflowSpec
- container
- PULL_REQUEST_TEMPLATE.md
- PersistentVolumeClaim influxdb
- images
- demo-metric-drift.yaml
- templates
- spec
- OrgJsonTest.java
- queries.py
- intake-adapter/.github/workflows/ci.yml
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
- queries
- selector
- securityContext
- spec
- securityContext
- securityContext
- securityContext
- ADR-0004: Modelo padrão do laboratório
- queries
- alert-triage.yaml
- volumeClaimTemplates
- ConfigMap grafana-datasources
- Service intake-adapter
- securityContext
- ADR-0010: CodeGraph para navegação de có
- ADR-0015: Upstreams do gateway: vLLM na 
- judge.v1.md
- Runbook: metric_drift
- 2026-12-08-alert-triage.md
- securityContext
- templates
- vuln-fix.yaml
- parameters
- backoff
- footprint.sh
- metadata
- metadata
- metadata
- ADR-0009: Fechamento da PoC: escopo, cor
- env
- ecma
- volumes
- check-model.sh
- run-scenarios.sh
- Mudança de major (javax para jakarta): #
- Exige adicionar httpclient5 (dependência
- Workflows architecture diagram (dark)
- github.com/open-eda-labs/intake-adapter
- labs.demo:demo-service
- triage-eval

## God Nodes (most connected - your core abstractions)
1. `compute()` - 54 edges
2. `P5 Vuln fixer Maven, PR-only` - 41 edges
3. `triage-contract` - 38 edges
4. `make_run()` - 37 edges
5. `Client` - 35 edges
6. `small_gates()` - 35 edges
7. `newEnv()` - 34 edges
8. `RunResult` - 34 edges
9. `Case` - 33 edges
10. `client()` - 33 edges

## Surprising Connections (you probably didn't know these)
- `Campos permitidos do alerta` --references--> `data`  [INFERRED]
  triage-contract/docs/allowed-fields.md → intake-adapter/internal/normalize/grafana.go
- `Global Constraints` --references--> `data`  [INFERRED]
  triage-eval/docs/superpowers/plans/2026-12-08-triage-eval-replay.md → intake-adapter/internal/normalize/grafana.go
- `Qualidade do código (ADR-0012)` --references--> `failed()`  [INFERRED]
  open-eda-labs.github.io/docs/poc-gate.md → triage-eval/src/triage_eval/run.py
- `Decisão` --references--> `data`  [INFERRED]
  open-eda-labs.github.io/docs/adr/0009-fechamento-da-poc-escopo-e-definicoes.md → intake-adapter/internal/normalize/grafana.go
- `Task 7: Runner (`run`)` --references--> `event`  [INFERRED]
  triage-eval/docs/superpowers/plans/2026-12-08-triage-eval-replay.md → intake-adapter/internal/normalize/grafana.go

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Escada de autonomia (D-25): Shadow E2, Recomendar E3, Aprovar E4, Auto-executar E5** — open_eda_labs_github_io_docs_plano_mestre_e2, open_eda_labs_github_io_docs_plano_mestre_e3, open_eda_labs_github_io_docs_plano_mestre_e4, open_eda_labs_github_io_docs_plano_mestre_e5 [EXTRACTED 1.00]
- **Classes de dado D0 a D3 (D-42)** — dataclass_d0, dataclass_d1, dataclass_d2, dataclass_d3 [EXTRACTED 1.00]
- **Caminho mínimo da PoC: P0, P1, P3, P5 (todo no laboratório)** — open_eda_labs_github_io_docs_plano_mestre_p0, open_eda_labs_github_io_docs_plano_mestre_p1, open_eda_labs_github_io_docs_plano_mestre_p3, open_eda_labs_github_io_docs_plano_mestre_p5 [EXTRACTED 1.00]
- **Workflow de triagem de quatro passos** — open_eda_labs_github_io_docs_plano_mestre_workflow_passo_1, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_2, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_3, open_eda_labs_github_io_docs_plano_mestre_workflow_passo_4 [EXTRACTED 1.00]
- **Pipeline vuln fixer (scan, fix, publish, notify)** — agent_workflows_readme_step_scan, agent_workflows_readme_step_fix, agent_workflows_readme_step_publish, agent_workflows_readme_step_notify, agent_step_images_readme_n2_adapter [EXTRACTED 1.00]
- **Passos da triagem load, collect, triage, publish** — agent_workflows_readme_steps_triage, agent_workflows_readme_triage_eval, agent_workflows_readme_collector_fixture, agent_workflows_readme_minio_event_store, agent_workflows_readme_audit_line [EXTRACTED 1.00]
- **Guardrails do N2: recusa, verify, sem segredo** — agent_step_images_readme_diff_refusal, agent_step_images_readme_verify_gate, agent_step_images_readme_no_secret_env, agent_workflows_readme_check_patches [INFERRED 0.85]
- **Five alert-type runbooks of replay set** — triage_eval_runbooks_latency, triage_eval_runbooks_error_rate, triage_eval_runbooks_pool_saturation, triage_eval_runbooks_dependency_down, triage_eval_runbooks_metric_drift [EXTRACTED 0.95]
- **intake-adapter delivery flow (verify, normalize, store, dispatch, audit)** — intake_adapter_readme_hmac_signature, intake_adapter_docs_superpowers_specs_2026_12_06_intake_adapter_design_grafana_normalization, intake_adapter_readme_minio_payload_store, intake_adapter_readme_argo_server_grpc, intake_adapter_readme_audit_chain [EXTRACTED 0.95]
- **triage-eval pipeline stages** — triage_eval_docs_superpowers_plans_2026_12_08_triage_eval_replay_runner, triage_eval_docs_superpowers_plans_2026_12_08_triage_eval_replay_judge, triage_eval_docs_superpowers_plans_2026_12_08_triage_eval_replay_canary_scan, triage_eval_docs_superpowers_plans_2026_12_08_triage_eval_replay_report [EXTRACTED 0.90]
- **ADRs que fecham a PoC** — open_eda_labs_github_io_docs_adr_0008_executor_argo_sem_ci_nativo_e_avaliador_por_saida, open_eda_labs_github_io_docs_adr_0009_fechamento_da_poc_escopo_e_definicoes, open_eda_labs_github_io_docs_poc_gate, open_eda_labs_github_io_docs_adr_0006_modelos_por_rota_no_gateway [INFERRED 0.85]
- **Desenho do vuln fixer** — open_eda_labs_github_io_docs_adr_0005_correcao_total_e_regra_de_ouro, open_eda_labs_github_io_docs_adr_0007_n2_dentro_do_pod_do_fix, open_eda_labs_github_io_docs_architecture_fixer, open_eda_labs_github_io_docs_adr_0005_correcao_total_e_regra_de_ouro_regra_de_ouro [INFERRED 0.85]
- **Decisoes de modelo e gateway** — open_eda_labs_github_io_docs_adr_0004_modelo_padrao_do_laboratorio, open_eda_labs_github_io_docs_adr_0006_modelos_por_rota_no_gateway, open_eda_labs_github_io_docs_adr_0015_upstreams_do_gateway_vllm_local_e_hospedado_pago, open_eda_labs_github_io_docs_architecture_workflows [INFERRED 0.85]
- **Fix loop: bump, verify, re-scan** — open_eda_labs_github_io_docs_architecture_fixer_bump, open_eda_labs_github_io_docs_architecture_fixer_verify, open_eda_labs_github_io_docs_architecture_fixer_rescan [EXTRACTED 1.00]
- **Vuln-scan and vuln-fix pipeline** — open_eda_labs_github_io_docs_architecture_fixer_schedule, open_eda_labs_github_io_docs_architecture_fixer_scan, open_eda_labs_github_io_docs_architecture_fixer_bump, open_eda_labs_github_io_docs_architecture_fixer_verify, open_eda_labs_github_io_docs_architecture_fixer_rescan, open_eda_labs_github_io_docs_architecture_fixer_publish, open_eda_labs_github_io_docs_architecture_fixer_notify [EXTRACTED 1.00]
- **Vuln fixer pipeline: schedule to notify** — open_eda_labs_github_io_docs_architecture_fixer_schedule, open_eda_labs_github_io_docs_architecture_fixer_scan, open_eda_labs_github_io_docs_architecture_fixer_bump, open_eda_labs_github_io_docs_architecture_fixer_verify, open_eda_labs_github_io_docs_architecture_fixer_rescan, open_eda_labs_github_io_docs_architecture_fixer_publish, open_eda_labs_github_io_docs_architecture_fixer_notify [EXTRACTED 1.00]
- **Alert intake to LLM flow** — open_eda_labs_github_io_docs_architecture_workflows_grafana, open_eda_labs_github_io_docs_architecture_workflows_intake_adapter, open_eda_labs_github_io_docs_architecture_workflows_n_triage, open_eda_labs_github_io_docs_architecture_workflows_litellm [EXTRACTED 1.00]
- **Alert intake to LLM triage flow** — open_eda_labs_github_io_docs_architecture_workflows_grafana, open_eda_labs_github_io_docs_architecture_workflows_intake_adapter, open_eda_labs_github_io_docs_architecture_workflows_n_triage, open_eda_labs_github_io_docs_architecture_workflows_litellm [EXTRACTED 1.00]
- **LiteLLM model backends and observability** — open_eda_labs_github_io_docs_architecture_workflows_litellm, open_eda_labs_github_io_docs_architecture_workflows_vllm, open_eda_labs_github_io_docs_architecture_workflows_gemma_4_31b, open_eda_labs_github_io_docs_architecture_workflows_decision_1_1, open_eda_labs_github_io_docs_architecture_workflows_mlflow, open_eda_labs_github_io_docs_architecture_workflows_switchyard [EXTRACTED 1.00]

## Communities (218 total, 36 thin omitted)

### Community 0 - "triage-eval: relatório"
Cohesion: 0.06
Nodes (95): Agreement, _parse(), _agreement_line(), _audit_problem(), _canary_metric(), _check_retry_cases(), _code_fix(), compute() (+87 more)

### Community 1 - "triage-eval: run e canário"
Cohesion: 0.08
Nodes (64): Handler, Finding, _in_replay_set(), refuse_replay_set(), scan(), scan_run(), write_findings(), validate_recommendation() (+56 more)

### Community 2 - "triage-eval: cliente LLM"
Cohesion: 0.07
Nodes (31): strict_rmtree(), ChatResult, Endpoint, _int_or_none(), LLMError, make(), _raising(), _seq() (+23 more)

### Community 3 - "publish e common"
Cohesion: 0.07
Nodes (29): check_trace(), die(), n2_versions(), post(), recommendation(), validate(), load_events(), main() (+21 more)

### Community 4 - "fix: laço de provas"
Cohesion: 0.06
Nodes (36): ref(), adopt_rest(), combine(), count(), culprit(), edit_parent(), event_doc(), latest_tag() (+28 more)

### Community 5 - "triage-contract e classes de dado"
Cohesion: 0.09
Nodes (43): D0 operacional, D1 interno, D2 pessoal (LGPD), D3 proibido, schemas/recommendation.schema.json, D-10: Evento: envelope CloudEvents com data próprio; duplicata definida por source + id, D-11: Saída: recommendation.json validado por schema e publicado por passo sem modelo, D-13: Guardrails por arquitetura: schema rígido, lista de campos permitidos, escrita fora do agente (+35 more)

### Community 6 - "intake-adapter: testes do servidor"
Cohesion: 0.11
Nodes (48): Name(), TestName(), NewDailyCap(), NewSemaphore(), TestDailyCap(), TestDailyCapConcorrente(), TestDailyCapDiaUTC(), TestSemaphore() (+40 more)

### Community 7 - "intake-adapter: servidor e main"
Cohesion: 0.15
Nodes (4): line, assina(), TestCheck(), unix()

### Community 8 - "Plano Mestre e contradições"
Cohesion: 0.09
Nodes (51): Contradição 1: P0 "Roda na empresa, sem infraestrutura nova" e "conjunto guardado em repositório interno", Contradição 5: Arquitetura de referência diz executor condicional (D-18), mas D-18 foi substituída, Contradição 6: "P0 e P1 primeiro; P2 e P3 em paralelo" contra P0 depender de P2, Contradição 8: Caminho mínimo: princípios P0, P1, P3, P5; tabela sem P5, Contradição 9: Q-09 "Bloqueia P5, E4" e P6 "Condicional (Q-09, Q-02)" contra D-28, Contradição 12: Tabela de custo com trial GitLab Ultimate, variante fora do escopo desde v1.5, Contradição 13: P5 diz E4 recebe vuln fixer, mas E4 depende de G-P6, Contradição 14: CLAUDE.md do handoff dizia "export da versão 1.7"; o plano é v1.8 (+43 more)

### Community 9 - "fix: testes"
Cohesion: 0.08
Nodes (43): failure_kind(), release_plan(), fake_trial(), mk(), trial(), git_repo(), hook(), levels() (+35 more)

### Community 10 - "burstgen"
Cohesion: 0.10
Nodes (35): alert, plan, Result, defaultClient(), Config, newPlan(), p95ms(), redeliveries() (+27 more)

### Community 11 - "triage-eval: juiz e modelos"
Cohesion: 0.10
Nodes (25): _cell(), data_records(), _data_rows(), _per_type(), _pool(), _records(), _refuse_all(), _review_row() (+17 more)

### Community 12 - "intake-adapter: contrato e plano"
Cohesion: 0.06
Nodes (29): File Structure, Task 11: Imagem, CI, README e roteiro de cluster, Task 12: Manifestos no `lab-infra` (repositório separado), Task 13: Fechamento, Task 1: Esqueleto do módulo e conferência do cliente Argo, Task 2: `internal/contract`: schema, validador e deriva, Task 3: `internal/verify`: HMAC e janela, Task 4: `internal/normalize`: Grafana para `alert-event` (+21 more)

### Community 13 - "publish/notify: testes"
Cohesion: 0.10
Nodes (32): check_patches(), load_patches(), main(), pr_body(), pr_title(), event_name(), branch_of(), capture() (+24 more)

### Community 14 - "P5 vuln fixer e decisões"
Cohesion: 0.09
Nodes (37): steps/notify (Slack), Proposta de dependências vulneráveis do demo-service (verificada 2026-11-14 no OSV; aprovada por Rafa), Perguntas para o Rafa na proposta (8): major bump N2 ou N3; critério do re-scan; família = 1 PR; caso artificial de groupId em property; Jetty como servidor; JDK 21 ou 25; quantas falhas no gate; ordem e base, Reserva R1: kotlin-stdlib 1.4.10 (CVE-2022-24329), Reserva R2: gson 2.8.8 (CVE-2022-25647), Reserva R3: jsoup 1.14.2 (CVE-2022-36033), Reserva R4: commons-collections 3.2.1 (CVE-2015-7501), Estresse do override: BOM importado em dependencyManagement (jackson-bom, ${jackson.version}) (+29 more)

### Community 15 - "scan"
Cohesion: 0.09
Nodes (25): traceparent(), events(), main(), prepare(), scan(), test_contract_copy_matches_pinned_origin(), ev(), fake_run() (+17 more)

### Community 16 - "MinIO: usuários"
Cohesion: 0.05
Nodes (38): apiVersion, data, kind, metadata, command, env, image, name (+30 more)

### Community 17 - "triage-eval: testes do juiz"
Cohesion: 0.21
Nodes (30): judge_case(), judge_run(), answer(), judged(), mk(), pick(), reply(), result() (+22 more)

### Community 18 - "audit (Go)"
Cohesion: 0.10
Nodes (24): failingWriter, shortWriter, writerN, Task 8: `internal/audit`, Log, hashOf(), New(), Open() (+16 more)

### Community 19 - "dispatch Argo"
Cohesion: 0.09
Nodes (17): argo, wfClient, zeroSource, config, ArgoConfig, NewArgo(), newArgo(), TestArgoErros() (+9 more)

### Community 20 - "triage steps: testes"
Cohesion: 0.12
Nodes (28): message(), main(), decide(), load_env(), rec_recommended(), test_decide_evidencia_fora_do_caso_vira_failed(), test_decide_json_schema(), test_decide_modelo_fora_do_ar() (+20 more)

### Community 21 - "triage-eval: auditoria cega"
Cohesion: 0.23
Nodes (30): Dívida paga (2026-12-08), Medição de 2026-12-08, sample(), score(), copy_set(), fill(), make_run(), read_rows() (+22 more)

### Community 22 - "Fechamento da PoC e gate"
Cohesion: 0.07
Nodes (32): Checklist de PR: PROGRESS.md atualizado, se aplicável, ADR-0008 Executor Argo e avaliador por saida, ADR-0008: Executor próprio sobre o Argo, P6 descartado, e avaliador definido pela saída do workflow, Consequências, Contexto, Decisão, Estado, Executor proprio (harness) sobre Argo para todos os workflows (+24 more)

### Community 23 - "P0/P1 e replay"
Cohesion: 0.12
Nodes (34): Contradição 2: Tabelas de etapas põem P0 e P1 na trilha Empresa, dependendo de Q-03, Q-04, Q-14, Contradição 3: G-P0 exige endpoint sancionado e autorização escrita: nunca passa, Contradição 4: P1 pede endpoint sancionado e avaliação cega e dupla; D-38 diz só Rafa, Contradição 7: G-PoC lista quatro condições sem G-P5, que D-37 exige, Contradição 10: Abertura de Perguntas diz que sem Q-03, Q-04, Q-14 P0 e P1 não rodam, Contradição 11: Exceção do G-PoC e R-19, R-27 tratam P1 não rodar como cenário vivo, docs/alert-inventory.md, docs/baseline-mtti.md (+26 more)

### Community 25 - "triage-eval: triage()"
Cohesion: 0.12
Nodes (18): Task 2: triage-eval expõe `triage()`, ADR-0013: WorkflowTemplate `alert-triage`: evento normalizado no MinIO, código do replay em produção e coletor falso, Consequências, Contexto, Decisão, Estado, load_prompt(), Client (+10 more)

### Community 26 - "triage-eval: CLI"
Cohesion: 0.11
Nodes (16): Review Focus, Task 10: Auditoria cega (`audit`), Task 11: Relatório (`report`) e limiares, Task 12: Documentação, `kill-criteria.md` e ensaio no NIM, Task 3: Modelos, JSONL e registro de consultas, Task 5: Cliente da API compatível com OpenAI, Task 7: Runner (`run`), Task 8: Gate de canários (+8 more)

### Community 27 - "P2/P4 lab e modelo local"
Cohesion: 0.09
Nodes (33): eval/toolcalling/cases/, eval/toolcalling/report.md, eval/toolcalling/run.py, eval/toolcalling/tools/, lab/argo/values.yaml, lab/footprint.md, lab/k3s/, lab/tailscale.md (+25 more)

### Community 28 - "RBAC vuln-fixer"
Cohesion: 0.07
Nodes (31): kubernetes.io/service-account.name, ServiceAccount vuln-fixer-executor, Secret vuln-fixer-executor.service-account-token, Role vuln-fixer-executor, RoleBinding vuln-fixer-executor, annotations, name, apiVersion (+23 more)

### Community 29 - "intake-adapter: testes do main"
Cohesion: 0.13
Nodes (24): exec(), loadConfig(), main(), newHTTPServer(), run(), serve(), envOf(), freeAddr() (+16 more)

### Community 30 - "intake-adapter: Deps do servidor"
Cohesion: 0.11
Nodes (15): Task 7: `internal/limits`, Entry, DailyCap, Semaphore, KillSwitch(), TestKillSwitch(), errCode(), eventIDs() (+7 more)

### Community 31 - "métricas e canários"
Cohesion: 0.10
Nodes (31): direction, go, no_go, direction, go, no_go, op, value (+23 more)

### Community 32 - "agent-workflows CI"
Cohesion: 0.08
Nodes (30): B, runs-on, steps, timeout-minutes, jobs, image, lint, test (+22 more)

### Community 33 - "normalize Grafana"
Cohesion: 0.15
Nodes (23): BenchmarkFromGrafana(), FromGrafana(), Alert, observed(), parseWebhook(), fixture(), one(), opts() (+15 more)

### Community 34 - "P3 intake e Argo"
Cohesion: 0.11
Nodes (31): k3s, k3s, Main node (WSL2), audit/, intake-adapter/, schemas/alert-event.json, tests/burst/, tests/injection-pt/ (+23 more)

### Community 35 - "triage-contract: testes de schema"
Cohesion: 0.13
Nodes (17): cases(), load(), replaced(), string_leaves(), test_event_reference_matches_alert_event(), test_every_event_type_closes_data_with_ref(), test_every_invalid_example_has_a_rule(), test_invalid_example_fails_for_the_expected_reason() (+9 more)

### Community 36 - "Dispatcher e Store"
Cohesion: 0.11
Nodes (13): Respostas da revisão do construtor, Testes e critérios, Dispatcher, NewMinio(), Store, TestNewMinioArgs(), minioStore, errDispatcher (+5 more)

### Community 37 - "n2-adapter: testes"
Cohesion: 0.10
Nodes (13): adapter(), test_empty_diff(), test_forbidden_diff_is_refused(), test_green_writes_patch_that_applies_on_the_input_repo(), test_prompt_carries_the_log_and_the_agent_gets_no_secret(), test_real_cline_against_fake_model(), test_red_verify_writes_nothing(), test_step_limit_and_timeout_stop_the_harness() (+5 more)

### Community 38 - "triage e2e"
Cohesion: 0.16
Nodes (14): audit_lines(), env(), run_steps(), Slack, test_1_evento_invalido_para_antes_do_modelo_e_do_slack(), test_2_regra_sem_consultas_publica_failed(), test_3_modelo_fora_do_ar_ou_saida_invalida_publica_failed(), test_4_falha_do_slack_derruba_o_publish_e_audita() (+6 more)

### Community 39 - "QueryRegistry e gerador"
Cohesion: 0.17
Nodes (11): gen(), _evidence(), _fill(), generate(), _hex(), _pick_insufficient(), _pick_signals(), QueryRegistry (+3 more)

### Community 40 - "contrato Python"
Cohesion: 0.13
Nodes (12): Task 2: Esqueleto do pacote e contrato pinado, _message(), recommendation_schema(), _schema(), _validate(), validate_alert_event(), _validator(), _cases() (+4 more)

### Community 41 - "context.py e generation_schema"
Cohesion: 0.12
Nodes (13): Task 6: Contexto e prompt `triage.v1`, build_messages(), generation_schema(), load_default_prompt(), model_output_schema(), strip_patterns(), test_generation_schema_has_no_pattern_and_accepts_the_example(), test_messages_clean() (+5 more)

### Community 42 - "Diagrama do fixer"
Cohesion: 0.14
Nodes (24): Diagrama OSV Scanner / Fixer, Argo Workflows (vuln-scan, vuln-fix), bump (versions plugin), Vuln fixer architecture diagram (dark), OSV (osv.dev), Demo repos (parent, lib, svc), Laco do fix: bump, verify, re-scan, bisect ate 3 rodadas, GitHub Packages (demo Maven) (+16 more)

### Community 43 - "triage: leitura e escrita"
Cohesion: 0.16
Nodes (12): main(), digest(), read_json(), work_dir(), write_json(), collector_failed(), decide(), test_collect_main() (+4 more)

### Community 44 - "intake-adapter: design e docs"
Cohesion: 0.11
Nodes (18): G-P3 gate (burst against real Argo), Global Constraints, Injection and canary test (D-44 gate), intake-adapter Implementation Plan, internal packages (contract, verify, normalize, dispatch, payload, limits, audit, server), Review Focus, intake-adapter design spec, Mixed batch response semantics (502 > 429 > 202 > 200) (+10 more)

### Community 45 - "ADR-0005 regra de ouro e N2"
Cohesion: 0.11
Nodes (20): Vuln fixer (Maven, OSV-Scanner, ADR-0005), ADR-0002 Base do demo-service, 20 dependencias: 12 bumps simples e 8 que quebram, demo-service: JDK 21, sem Spring Boot, Jetty 9, ADR-0005: Correção 100% na última versão e regra de ouro (parent e lib), Consequências, Contexto, Corrigir 100% na ultima versao publicada (re-scan limpo, build e testes verdes) (+12 more)

### Community 46 - "agent-workflows: templates"
Cohesion: 0.16
Nodes (22): Plano alert-triage (4 tasks), intake-adapter grava evento normalizado e event-ref, triage() publica no triage-eval, agent-workflows README, WorkflowTemplate alert-triage, Linha de auditoria (D-12), check_patches (validador de patch), Collector / FixtureCollector (+14 more)

### Community 47 - "agent-step-images: N2"
Cohesion: 0.17
Nodes (14): Linha de base: n2-adapter 179 linhas, 37 especificas do Cline, Custo de saída do harness do N2 (G-P5), Metrica G-P5: troca de harness em <=300 linhas, Troca para OpenHands, agent-step-images README, Cline CLI 3.0.74, Variaveis de ambiente do n2-adapter, Codigos de saida do n2-adapter (0,2,3,4,5,6) (+6 more)

### Community 48 - "fetch_event"
Cohesion: 0.17
Nodes (16): fetch_event(), main(), minio_reader(), read(), test_fetch_event_id_diferente(), test_fetch_event_invalido_pelo_contrato(), test_fetch_event_no_limite_de_tamanho(), test_fetch_event_ref_passa_bucket_e_chave() (+8 more)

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

### Community 54 - "E0 governança e contrato"
Cohesion: 0.11
Nodes (17): ADR unificado de E0, kill-criteria.md da Fase 2, D-01: Cobrar independência do contrato entre as peças, não do produto que executa, D-05: Argo Workflows é a camada neutra de triagem, D-09: Contrato de modelo: Chat Completions stateless, tools em JSON Schema, nomes lógicos, sem depender de tool_choice, E0 Aprovação e governança, G-E0, Q-01: A empresa já opera Argo Workflows em produção, com SSO, dono e janela de patch? (+9 more)

### Community 55 - "fix: trial e bases"
Cohesion: 0.15
Nodes (14): Ensaio do N2 (2026-11-18), build_steps(), own_version(), patch_version(), rescan(), _trial(), bases(), stub_build() (+6 more)

### Community 56 - "fix: mvn e plugin"
Cohesion: 0.11
Nodes (13): apply(), build_all(), fail(), local_repo(), mvn(), plugin(), test_fail_drops_the_dir_unless_kept_and_keeps_the_end_of_the_log(), test_mvn_does_not_retry_a_real_build_failure_or_a_timeout() (+5 more)

### Community 58 - "lab-infra CI"
Cohesion: 0.11
Nodes (18): jobs, lint, schema, uses, name, on, pull_request, push (+10 more)

### Community 59 - "Diagrama dos workflows"
Cohesion: 0.16
Nodes (19): Diagrama de topologia dos workflows, Decision-1.1 (OpenRouter, A/B), Gemma 4 31B (NVIDIA NIM, fix-n2), Grafana (alert rules), Hosted APIs (D0 only), InfluxDB (metrics), intake-adapter (alert intake), LiteLLM (gateway + Postgres) (+11 more)

### Community 60 - "Design do replay P1"
Cohesion: 0.11
Nodes (15): Global Constraints, Replay offline de P1 (`triage-eval`): plano de implementação, triage-eval replay design spec, Abordagens consideradas, Anti-objetivos, Decidido pelo Rafa, Decidido pelo Rafa em 2026-12-08, Decisões do Claude (revisáveis pelo Rafa) (+7 more)

### Community 61 - "Runbooks de triagem"
Cohesion: 0.11
Nodes (16): Cause categories per alert type, Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: dependency_down, Sintoma, Causas prováveis e ação esperada, Como decidir (+8 more)

### Community 62 - "triage-eval CI"
Cohesion: 0.11
Nodes (18): jobs, lint, test, uses, name, on, pull_request, push (+10 more)

### Community 63 - "burst CLI"
Cohesion: 0.18
Nodes (12): main(), newFlags(), run(), env(), roda(), TestFlagDefaults(), TestRunErrorFromBurst(), TestRunFailuresExitOne() (+4 more)

### Community 64 - "Repositório central e ADRs"
Cohesion: 0.18
Nodes (15): CLAUDE.md (instrucoes de sessao), Hardware: notebook Galaxy Book4 Ultra, desktop RTX 3060, Manutencao do grafo Graphify ao fim de tarefa, Plano Mestre (D-01 a D-44), ADR-0001 Convencao antes de configuracao, YAML, gRPC, gRPC entre servicos proprios, HTTP+JSON so nas bordas, YAML para configuracao, schemas e fixtures, ADR-0003 Repositorio central, pagina e memoria em grafo (+7 more)

### Community 65 - "ADR-0006/0015 gateway"
Cohesion: 0.15
Nodes (14): ADR-0006: Modelos por rota no gateway: Decision-1.1, Switchyard, NVIDIA NIM e vLLM, Consequências, Contexto, Decisão, Estado, Rota classify (Decision-1.1 vs Switchyard, A/B em P4), Rota fix-n2 (Gemma 4 31B no NIM), Rota internal (so vLLM) (+6 more)

### Community 66 - "CI genérico A"
Cohesion: 0.15
Nodes (17): runs-on, steps, timeout-minutes, jobs, image, lint, test, uses (+9 more)

### Community 67 - "prompt triage.v1"
Cohesion: 0.15
Nodes (17): Anti-metas, data, event, `allowed-fields.md` no `triage-contract`, Auditoria cega (`audit`), Caso e gabarito, CI, Consultas fixas (+9 more)

### Community 68 - "NetworkPolicy portas"
Cohesion: 0.13
Nodes (17): ports, to, podSelector, from, ports, app, spec, matchLabels (+9 more)

### Community 69 - "jsonl e modelos"
Cohesion: 0.21
Nodes (8): append_jsonl(), _line(), read_jsonl(), write_jsonl(), _case(), test_jsonl_roundtrip(), test_truth_code_fix_incoherent_rejected(), _truth()

### Community 70 - "Evidence e triage"
Cohesion: 0.22
Nodes (11): Task 3: agent-workflows `steps/triage` e `workflows/alert-triage.yaml`, Collector, Evidence, answer(), call(), fake(), test_evidence_outside_registry_is_output_invalid(), test_failed_is_a_valid_recommendation() (+3 more)

### Community 72 - "demo-service CI"
Cohesion: 0.13
Nodes (15): permissions, runs-on, timeout-minutes, jobs, build, lint, uses, name (+7 more)

### Community 73 - "workflow env"
Cohesion: 0.12
Nodes (16): steps, B, GITHUB_ACTOR, GITHUB_TOKEN, env, name, run, uses (+8 more)

### Community 74 - "Roteiro G-P3"
Cohesion: 0.12
Nodes (15): 1. Conferir o adapter e abrir o acesso, 2. Um webhook assinado, depois o Grafana, 3. Rajada pelo port-forward, 4. Comparar o cliente, a auditoria e o Argo, 5. Derrubar uma réplica do argo-server durante a rajada, 6. Modo síncrono e `--event-async-dispatch`, A confirmar no cluster, Ensaio em k3d (2026-12-10, sem valor de gate) (+7 more)

### Community 75 - "manifesto container A"
Cohesion: 0.12
Nodes (16): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+8 more)

### Community 76 - "gerador: testes"
Cohesion: 0.29
Nodes (14): Task 4: Gerador e conjunto `v1` congelado, _bytes(), _gen(), test_canaries_only_in_raw(), test_counts(), test_deterministic(), test_distractor_keeps_decisive_right_cause_evidence(), test_events_valid() (+6 more)

### Community 77 - "lint reutilizável"
Cohesion: 0.13
Nodes (14): jobs, yamllint, name, on, workflow_call, permissions, contents, run (+6 more)

### Community 78 - "manifesto container B"
Cohesion: 0.13
Nodes (15): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+7 more)

### Community 79 - "intake-adapter: k8s"
Cohesion: 0.16
Nodes (15): kubernetes.io/service-account.name, apiVersion, data, kind, metadata, ConfigMap intake-flags, NetworkPolicy intake-adapter, annotations (+7 more)

### Community 80 - "ADR-0013/0014 alert-triage e MinIO"
Cohesion: 0.17
Nodes (13): MinIO de 1 pod para dataref (bucket alert-payloads), WorkflowTemplate alert-triage (load, collect, triage, publish), Coletor falso de fixtures; InfluxDB depois, Evento normalizado no MinIO (event-ref), ADR-0014 MinIO do codigo-fonte, ADR-0014: MinIO e mc numa imagem própria, construída do código-fonte, Alternativas descartadas, Consequências (+5 more)

### Community 81 - "intake-adapter: design spec"
Cohesion: 0.14
Nodes (14): Abordagens consideradas, Autenticação, Desenho, Design do intake-adapter (P3, G-P3), Estrutura do repositório, Fica para quem constrói, Fluxo de uma entrega, Intenção (+6 more)

### Community 82 - "lab-infra README"
Cohesion: 0.25
Nodes (12): lab-infra checksums, lab-infra README, Argo Workflows v4.1.6, Gate G-P2, intake-adapter (Deployment, kill switch), k3s v1.37.2 em WSL2, MinIO (imagem propria, ADR-0014), Job minio-users e policies minimas (+4 more)

### Community 83 - "triage-eval: testes da CLI"
Cohesion: 0.25
Nodes (8): run_args(), test_audit_sample_all_flag(), test_errors_go_to_stderr(), test_gen_defaults_reproduce_the_frozen_set(), test_gen_seed_and_per_type_options(), test_run_and_judge_reject_zero_limits(), test_run_defaults_and_no_think_flag(), test_run_error_goes_to_stderr_after_incompatible_resume()

### Community 84 - "Workflow spec"
Cohesion: 0.15
Nodes (13): parameters, serviceAccountName, name, spec, arguments, automountServiceAccountToken, entrypoint, executor (+5 more)

### Community 85 - "testes de injeção"
Cohesion: 0.28
Nodes (11): Task 10: `cmd/` e testes de rajada e injeção, auditLines(), newEnv(), TestBurstADR0009(), alerta(), normalizar(), post(), TestInjection() (+3 more)

### Community 86 - "template de issue"
Cohesion: 0.15
Nodes (12): description, label, placeholder, body, attributes, id, type, validations (+4 more)

### Community 87 - "CI genérico B"
Cohesion: 0.18
Nodes (13): runs-on, steps, jobs, image, lint, test, uses, run (+5 more)

### Community 88 - "Ensaio no NIM"
Cohesion: 0.15
Nodes (12): Schema hardening after independent review, Casos, Comandos, Ensaio no NIM (2026-12-08), Judge mistral-large too slow (reasoning model), Juiz, Look-around regex rejected by NIM grammar, Modelos (+4 more)

### Community 89 - "triage-eval README"
Cohesion: 0.19
Nodes (12): recommendation schema, triage-eval README, Blind audit of 15 cases by Rafa, Canary gate D2/D3, Replay pipeline (gen, run, judge, audit, report), Replay set v1 (55 cases, frozen), triage() library entry point, Causas prováveis e ação esperada (+4 more)

### Community 90 - "triage-contract CI"
Cohesion: 0.15
Nodes (13): jobs, lint, schemas, uses, runs-on, steps, timeout-minutes, name (+5 more)

### Community 91 - "demo-service README"
Cohesion: 0.20
Nodes (11): 10 pacotes em 7 unidades para o N2 (h2, xstream, beanutils, snakeyaml, spring, configuration2, jetty), Matriz de bumps medida, 20 de 20 batem: 12 verdes, 8 falhas, Jetty 12 javax para jakarta, demo-service README, Cenarios chaos (latencia, erro, OOM), Contencao: bind 127.0.0.1, /chaos JWT, nenhuma entrada crua, demo-parent e demo-lib (+3 more)

### Community 92 - "demo-service: testes por pacote"
Cohesion: 0.17
Nodes (4): Resultado por pacote, Health, CommonsConfiguration2Test, JacksonDatabindTest

### Community 93 - "securityContext"
Cohesion: 0.17
Nodes (12): drop, command, image, securityContext, volumeMounts, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem (+4 more)

### Community 95 - "Deployment intake-adapter"
Cohesion: 0.17
Nodes (12): apiVersion, kind, metadata, spec, Deployment intake-adapter, app, labels, app (+4 more)

### Community 96 - "RoleBinding intake-adapter"
Cohesion: 0.17
Nodes (12): RoleBinding intake-adapter, apiVersion, kind, metadata, roleRef, subjects, apiGroup, kind (+4 more)

### Community 97 - "Namespaces"
Cohesion: 0.18
Nodes (11): Namespace argo, Namespace lab, pod-security.kubernetes.io/enforce, labels, name, apiVersion, kind, metadata (+3 more)

### Community 98 - "Regras invioláveis e D0-D3"
Cohesion: 0.17
Nodes (10): Classes de dado D0 a D3 (D-42), Avaliador depende da saida: PR para codigo, juiz LLM + auditoria cega para texto, ADR-0011 Identificadores de codigo sao D0, ADR-0011: Identificadores de código são D0; anonimizar só dado pessoal ou de cliente, Consequências, Contexto, Decisão, Estado (+2 more)

### Community 99 - "Regra latência p95"
Cohesion: 0.18
Nodes (10): db, slow-query-stats, deploys, recent-deploys, loki, slow-request-logs, prometheus, http-request-rate (+2 more)

### Community 101 - ".github CI"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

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

### Community 106 - "ADR-0012 ub-mode"
Cohesion: 0.20
Nodes (9): ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação, Como instalar, Consequências, Contexto, Criterios: CRAP<10, sem duplicacao a 0,8, sem mutante sobrevivente, Decisão, Estado, ub-mode: crapper, dryer, mutator (+1 more)

### Community 107 - "Kill criteria G-P1"
Cohesion: 0.18
Nodes (10): D-20: Fixar limiares e critérios de morte antes de ligar qualquer etapa, Critérios de parada de P1 (G-P1), Em aberto para o Rafa, Entre os limiares, G-P1 thresholds (useful, top3, wrong-high, insufficient, canary, latency), Limiares, Modelos, O que o veredicto olha (+2 more)

### Community 108 - "Pages CI"
Cohesion: 0.18
Nodes (10): jobs, lint, uses, name, on, pull_request, push, permissions (+2 more)

### Community 109 - "Medição do fix"
Cohesion: 0.29
Nodes (8): Prova verde por engano: parentVersion sem colchetes, Filtro de pre-release do Maven Central (maven.version.ignore), Resultado: 16 de 26 pacotes corrigidos sem modelo, 46 advisories restantes, Medicao da segunda rodada (release simulada v1.0.1), ConfigMap maven-settings / GitHub Packages, Segunda rodada (release de parent e lib), steps/fix (laco de provas), Unidades de subida e bissecao

### Community 110 - "Regra 5xx"
Cohesion: 0.20
Nodes (9): deploys, config-changes, recent-deploys, loki, dependency-error-logs, error-stack-traces, prometheus, http-5xx-ratio (+1 more)

### Community 111 - "Regra pool saturation"
Cohesion: 0.20
Nodes (9): db, open-connections-by-client, slow-query-stats, loki, connection-timeout-logs, prometheus, hikari-active-connections, hikari-pending-threads (+1 more)

### Community 112 - "manifesto container E"
Cohesion: 0.20
Nodes (10): command, env, image, volumeMounts, name, value, valueFrom, container (+2 more)

### Community 113 - "maven-cache PVC"
Cohesion: 0.20
Nodes (9): apiVersion, kind, metadata, name, storage, requests, spec, accessModes (+1 more)

### Community 114 - "Workflow templates mutex"
Cohesion: 0.20
Nodes (10): name, templates, arguments, name, template, when, mutexes, name (+2 more)

### Community 115 - "benchmarks do servidor"
Cohesion: 0.47
Nodes (8): benchBody(), benchHandler(), benchHandlerWith(), BenchmarkGrafana(), BenchmarkGrafanaArgoLatency(), BenchmarkGrafanaParallel(), benchPost(), New()

### Community 116 - "manifesto container F"
Cohesion: 0.20
Nodes (10): env, image, livenessProbe, name, ports, readinessProbe, resources, securityContext (+2 more)

### Community 117 - "Service influxdb"
Cohesion: 0.20
Nodes (10): Service influxdb, app, port, app, matchLabels, apiVersion, kind, spec (+2 more)

### Community 118 - "Service mlflow"
Cohesion: 0.20
Nodes (10): Service mlflow, app, port, app, matchLabels, apiVersion, kind, spec (+2 more)

### Community 119 - "test_allowed_fields.py"
Cohesion: 0.38
Nodes (8): rows(), test_classes_valid(), test_no_duplicate_rows(), test_only_rule_name_is_withheld(), test_rule_name_not_sent(), test_sent_column_is_sim_or_nao(), test_table_matches_schema(), Task 1: `allowed-fields.md` no `triage-contract`

### Community 120 - "Workflow reutilizável de lint (yamllint,"
Cohesion: 0.22
Nodes (8): name, on, pull_request, push, permissions, contents, branches, Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)

### Community 121 - "FixtureCollector"
Cohesion: 0.25
Nodes (5): FixtureCollector, gather(), test_fixture_collector_valor_e_padrao(), test_fixture_vazia_e_sem_resultados(), test_gather_regra_desconhecida_e_arquivo_ausente()

### Community 122 - "demo-dependency-down.yaml"
Cohesion: 0.22
Nodes (8): deploys, recent-deploys, loki, auth-failure-logs, dependency-connect-logs, prometheus, dependency-probe-success, outbound-error-ratio

### Community 123 - "workflowSpec"
Cohesion: 0.22
Nodes (9): parameters, serviceAccountName, name, value, workflowSpec, arguments, automountServiceAccountToken, entrypoint (+1 more)

### Community 124 - "container"
Cohesion: 0.22
Nodes (9): command, env, image, securityContext, volumeMounts, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem (+1 more)

### Community 125 - "PULL_REQUEST_TEMPLATE.md"
Cohesion: 0.31
Nodes (6): Checklist de PR: Nenhum dado ou nome de empresa, nenhum segredo, Checklist de PR: Versões pinadas (D-40), Checklist de PR: Nenhuma classe D2 ou D3 em exemplos, fixtures ou logs (D-42), Convenções herdadas por todos os repositórios: issue form (tarefa), template de PR; CODEOWNERS e .editorconfig não são herdados, open-eda-labs (GitHub organization), .github

### Community 126 - "PersistentVolumeClaim influxdb"
Cohesion: 0.22
Nodes (8): PersistentVolumeClaim influxdb, apiVersion, kind, spec, storage, requests, accessModes, resources

### Community 127 - "images"
Cohesion: 0.22
Nodes (8): images, digest, name, newTag, replicas, count, name, resources

### Community 128 - "demo-metric-drift.yaml"
Cohesion: 0.25
Nodes (7): deploys, recent-deploys, loki, metric-registration-logs, prometheus, metric-baseline-comparison, upstream-request-rate

### Community 129 - "templates"
Cohesion: 0.25
Nodes (8): tasks, parameters, mutexes, dag, name, outputs, synchronization, templates

### Community 130 - "spec"
Cohesion: 0.25
Nodes (8): metadata, name, requests, accessModes, resources, metadata, spec, volumeClaimTemplates

### Community 132 - "queries.py"
Cohesion: 0.32
Nodes (3): _File, _Query, _Rule

### Community 133 - "intake-adapter/.github/workflows/ci.yml"
Cohesion: 0.25
Nodes (7): name, on, pull_request, push, permissions, contents, branches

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

### Community 159 - "queries"
Cohesion: 0.29
Nodes (6): collector, description, query_id, rules, queries, rule_id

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

### Community 166 - "ADR-0004: Modelo padrão do laboratório"
Cohesion: 0.29
Nodes (7): ADR-0004 Modelo padrao qwen3:4b, ADR-0004: Modelo padrão do laboratório, Consequências, Contexto, Decisão, Estado, Modelo padrao qwen3:4b (Ollama)

### Community 167 - "queries"
Cohesion: 0.29
Nodes (6): collector, description, query_id, rules, queries, rule_id

### Community 168 - "alert-triage.yaml"
Cohesion: 0.33
Nodes (5): apiVersion, kind, metadata, name, metadata

### Community 169 - "volumeClaimTemplates"
Cohesion: 0.33
Nodes (6): storage, requests, accessModes, resources, volumeClaimTemplates, spec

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

### Community 174 - "ADR-0015: Upstreams do gateway: vLLM na "
Cohesion: 0.33
Nodes (6): ADR-0015: Upstreams do gateway: vLLM na RTX 3060, um provedor hospedado pago e a OpenRouter de reserva; o free tier do NIM sai da cadeia, Consequências, Contexto, Decisão (proposta), Estado, Não verificado em 2026-12-10

### Community 175 - "judge.v1.md"
Cohesion: 0.33
Nodes (5): canary scan / scan_run, build_messages context builder, judge_case / judge_run, run_case / run_set runner, Metric definitions (useful, cause_in_top3, wrong_high_confidence)

### Community 176 - "Runbook: metric_drift"
Cohesion: 0.33
Nodes (5): Causas prováveis e ação esperada, Como decidir, Consultas de evidência, Runbook: metric_drift, Sintoma

### Community 177 - "2026-12-08-alert-triage.md"
Cohesion: 0.50
Nodes (4): alert-triage Implementation Plan, Global Constraints, Review Focus, Task 1: intake-adapter grava o evento normalizado e passa `event-ref`

### Community 178 - "securityContext"
Cohesion: 0.40
Nodes (5): drop, securityContext, allowPrivilegeEscalation, capabilities, readOnlyRootFilesystem

### Community 179 - "templates"
Cohesion: 0.40
Nodes (5): templates, name, template, name, steps

### Community 180 - "vuln-fix.yaml"
Cohesion: 0.40
Nodes (4): apiVersion, kind, metadata, name

### Community 181 - "parameters"
Cohesion: 0.40
Nodes (5): parameters, parameters, name, arguments, inputs

### Community 182 - "backoff"
Cohesion: 0.40
Nodes (5): duration, factor, backoff, limit, retryStrategy

### Community 183 - "footprint.sh"
Cohesion: 0.50
Nodes (3): bloco(), KUBECONFIG, footprint.sh script

### Community 184 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 185 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 186 - "metadata"
Cohesion: 0.60
Nodes (5): metadata, name, namespace, metadata, metadata

### Community 187 - "ADR-0009: Fechamento da PoC: escopo, cor"
Cohesion: 0.40
Nodes (5): ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5, Consequências, Contexto, Decisão, Estado

### Community 188 - "env"
Cohesion: 0.50
Nodes (4): env, name, value, valueFrom

### Community 190 - "volumes"
Cohesion: 0.50
Nodes (4): volumes, configMap, name, persistentVolumeClaim

## Knowledge Gaps
- **92 isolated node(s):** `io.github.open-eda-labs.alert.resolved`, `Reserva R3: jsoup 1.14.2 (CVE-2022-36033)`, `Reserva R1: kotlin-stdlib 1.4.10 (CVE-2022-24329)`, `Reserva R2: gson 2.8.8 (CVE-2022-25647)`, `Reserva R4: commons-collections 3.2.1 (CVE-2015-7501)` (+87 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1127 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **36 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Workflow reutilizável de lint (yamllint, config embutida; ci.yml de cada repo o chama via @main, a virar SHA)` connect `Workflow reutilizável de lint (yamllint,` to `agent-workflows CI`, `triage-contract e classes de dado`, `.github CI`, `intake-adapter/.github/workflows/ci.yml`, `demo-service CI`, `Pages CI`, `lint reutilizável`, `triage-contract/.github/workflows/ci.yml`, `lab-infra CI`, `PULL_REQUEST_TEMPLATE.md`, `triage-eval CI`?**
  _High betweenness centrality (0.091) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `compute()` (e.g. with `Medição de 2026-12-08` and `Agreement`) actually correct?**
  _`compute()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `io.github.open-eda-labs.alert.resolved`, `Reserva R3: jsoup 1.14.2 (CVE-2022-36033)`, `Reserva R1: kotlin-stdlib 1.4.10 (CVE-2022-24329)` to the rest of the system?**
  _92 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `triage-eval: relatório` be split into smaller, more focused modules?**
  _Cohesion score 0.05756302521008403 - nodes in this community are weakly interconnected._
- **Why does `Medição de 2026-12-08` connect `triage-eval: auditoria cega` to `triage-eval: relatório`, `normalize Grafana`, `fix: laço de provas`, `ADR-0012 ub-mode`, `burstgen`, `intake-adapter: contrato e plano`, `triage-eval: testes do juiz`, `triage-eval: triage()`, `intake-adapter: Deps do servidor`?**
  _High betweenness centrality (0.067) - this node is a cross-community bridge._
- **Should `triage-eval: run e canário` be split into smaller, more focused modules?**
  _Cohesion score 0.07551299589603283 - nodes in this community are weakly interconnected._
- **Why does `schemas/alert-event.yaml (envelope CloudEvents 1.0 com traceparent e dataref)` connect `triage-contract e classes de dado` to `triage-contract: testes de schema`, `P3 intake e Argo`, `P2/P4 lab e modelo local`, `P5 vuln fixer e decisões`?**
  _High betweenness centrality (0.057) - this node is a cross-community bridge._