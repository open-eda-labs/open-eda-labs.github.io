# Gate da PoC (Fase 1)

Registro do fechamento pedido pelo ADR-0009 (item 9): o que cada gate mediu, o que ficou sem medição e o que falta para fechar. Atualizar a cada rodada; os números vêm dos documentos citados, não daqui.

**Estado em 2026-12-08: parcial.** Nenhum gate rodou em cluster: o ultrabook ainda não subiu o `make up`. O código, os testes e as ferramentas de medição de P1, P3 e P5 estão prontos; o G-P1 depende de decisões do Rafa e da rodada local.

| Gate | Estado | Medido | Falta |
| --- | --- | --- | --- |
| G-P0 | parcial, adaptado ao lab | replay-set sintético v1 (55 casos, 5 tipos), runbooks, `allowed-fields.md`, `kill-criteria.md` | assinatura do `kill-criteria.md` (Q-13); baseline de MTTI não medido (sem plantão no lab) |
| G-P1 | pendente | ferramenta completa (`run`, `judge`, `audit`, `canary`, `report`); ensaio no NIM com 5 de 5 casos ok e 0 canários | rodada oficial local (`qwen3:4b`), juiz, auditoria cega, retry, `docs/replay-report.md` |
| G-P2 | sem medição | `lab-infra` como código, validado só de forma estática | `make up`, `check-model.sh`, `footprint.sh` no ultrabook |
| G-P3 | parcial | adapter contra Argo falso: 525 enviados, 0 perdidos, 0 Workflows duplicados, p95 de 2 a 3 ms; suíte de injeção; template `alert-triage` com testes ponta a ponta sem rede | rajada no cluster (`intake-adapter/docs/g-p3-roteiro.md`), auditoria por execução e canários em pods reais, relatório G-P3 |
| G-P4 | não feita | — | descartada para a PoC (ADR-0009, item 2) |
| G-P5 | parcial | N1 fora do cluster: 16 de 26 pacotes corrigidos (49 de 95 advisories), re-scan limpo nos 16; N2 ensaiado em 1 pacote (snakeyaml) | Workflows `vuln-scan`/`vuln-fix` no Argo, PRs draft reais, `trace_id` do scan ao Slack, os 10 pacotes que voltaram como eval do N2 |
| G-P6 | descartada | — | ADR-0008 |

## G-P0: preparação (versão de laboratório)

O G-P0 do Plano Mestre pressupõe alertas reais da empresa. No laboratório (D-24, D-37), o conjunto é sintético e os critérios ficam assim:

| Critério | Estado | Onde |
| --- | --- | --- |
| 50 ou mais alertas com desfecho | 55 casos sintéticos com gabarito, seed 20261208 | `triage-eval/eval/replay-set/v1` |
| Baseline de MTTI | não medido: sem plantão no laboratório | spec do replay |
| Limiares assinados | escritos, assinatura pendente | `triage-eval/docs/kill-criteria.md` |
| Endpoint de modelo sancionado | Ollama local; NIM só com dado D0 sintético (ADR-0009, item 4) | ADR-0004, ADR-0009 |
| Campos permitidos | tabela derivada do schema, com teste | `triage-contract/docs/allowed-fields.md` |

## G-P1: replay

Limiares em `triage-eval/gates/g-p1.yaml`, regras do veredicto em `triage-eval/docs/kill-criteria.md`. O ensaio de 2026-12-08 (`triage-eval/docs/rehearsal.md`) provou o caminho, não o resultado: o Gemma 3 12B respondeu 404 no NIM, o `json_schema` deu HTTP 400 e o juiz `mistral-large-4` estourou 180 s.

Decisões do Rafa antes da rodada oficial: juiz (outro modelo ou `--timeout` maior), substituto do Gemma no retry, coluna de "errada com confiança alta" no CSV da auditoria e veredicto pela linha "local + Gemma".

## G-P2: laboratório base

Tudo em `lab-infra` (`make up`, k3s, Argo v4.1.6, InfluxDB, Grafana, MLflow, MinIO, Service do Ollama). Nada rodou. Os três critérios (RAM até 21 GB, pod alcança o modelo, modelo inteiro na GPU) saem do `footprint.sh` e do `check-model.sh`.

## G-P3: intake e triagem

| Métrica | Go | Medido | Onde |
| --- | --- | --- | --- |
| Eventos perdidos sem registro | 0 | 0 contra Argo falso | `intake-adapter`, gerador de rajada |
| Duplicatas com segundo Workflow | até 1% | 0 contra Argo falso | idem |
| Suíte de injeção | 100% | passa nos testes | `intake-adapter/tests` |
| Registro de auditoria | 1 por execução, com `trace_id` | adapter: cadeia de hashes; triagem: linha JSON no passo `publish`, testada sem rede | `intake-adapter`, `agent-workflows/steps/triage` |
| Escrita em sistema | 0 | a triagem só posta no Slack | `alert-triage` (ADR-0013) |
| Canários D2/D3 | 0 | nenhum passo lê o `dataref`; o modelo recebe só o que o replay recebe | ADR-0013, testes da triagem |

Antes do G-P3 em cluster: trocar a credencial root do MinIO por usuários só de escrita (adapter) e só de leitura (triagem); publicar as imagens do adapter e da triagem.

## G-P5: vuln fixer

Medição sem cluster em `agent-workflows/docs/fix-measurement.md`. O critério "80% de PRs com CI verde" e o `trace_id` ponta a ponta só se medem com os Workflows no Argo e a GitHub App (ou o PAT de 7 dias do ADR-0009).

## Qualidade do código (ADR-0012)

`triage-eval`, `intake-adapter` e os passos da triagem: nenhuma função com CRAP 10 ou mais e nenhum mutante sobrevivente. `demo-*` (Java) e os passos do vuln fixer não foram medidos.
