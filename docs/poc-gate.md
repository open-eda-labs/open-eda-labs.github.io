# Gate da PoC (Fase 1)

Registro do fechamento pedido pelo ADR-0009 (item 9): o que cada gate mediu, o que ficou sem medição e o que falta para fechar. Atualizar a cada rodada; os números vêm dos documentos citados, não daqui.

**Estado em 2026-12-10: parcial, 64% do fechamento** (o que se valida sem o Rafa está feito). Nenhum gate rodou no ambiente-alvo: o ultrabook ainda não subiu o `make up`. Houve um ensaio em k3d na sessão (abaixo). O código, os testes, as imagens e as ferramentas de medição de P1, P3 e P5 estão prontos; o G-P1 depende de decisões do Rafa e da rodada local.

## Avanço

Cada gate no escopo (ADR-0009: P4 e P6 fora) vale o mesmo. Dentro dele: 40% código e ferramenta prontos e testados, 20% validação local (sem cluster ou sem a rodada oficial) e 40% medição oficial no ambiente-alvo. Pendência que só espera assinatura conta metade.

| Gate | Código (40) | Local (20) | Oficial (40) | Total |
| --- | --- | --- | --- | --- |
| G-P0 | 40 | 20 | 20: falta assinar o `kill-criteria.md`; baseline de MTTI dispensado no lab | 80% |
| G-P1 | 40 | 20: ensaio no NIM, 5 de 5 | 0: rodada oficial não feita | 60% |
| G-P2 | 40 | 20: `make up` verde duas vezes seguidas num k3d v1.37.2 com as imagens construídas na sessão (o sandbox exigiu um wrapper do runc só no ensaio, que zera `oom_score_adj` negativo) | 0: `make up` no ultrabook | 60% |
| G-P3 | 40 | 20: Argo falso, suíte de injeção, ponta a ponta sem rede | 0: rajada no cluster | 60% |
| G-P5 | 40 | 20: N1 fora do cluster (16 de 26), N2 em 1 pacote | 0: Workflows no Argo e PRs reais | 60% |
| **PoC** | | | | **64%** |

Sem a parte oficial, o que depende só de código e validação local está em 100% (60 de 60). Os 36 pontos restantes são medição em cluster e rodadas oficiais, que dependem da lista do Rafa no `PROGRESS.md`.

Ensaio em k3d (2026-12-10), fora do ambiente-alvo e sem valor de gate: `make up` do `lab-infra`, depois alerta assinado no adapter, evento no MinIO, Workflow `alert-triage` com os quatro passos e o texto num receptor HTTP no lugar do Slack, com o mesmo trace_id do adapter. Rajada reduzida (53 envios, 13 duplicados): 40 aceitos, 40 Workflows, nenhum duplicado, 40 `Succeeded`. O modelo não foi chamado (regra da rajada sem consultas). Achados e corrigidos: o Argo v4 sobrescreve a variável `TRACEPARENT` do template, o que trocava o trace_id da triagem e derrubaria o `vuln-fix` (`agent-workflows` 29d0bbe); e o MLflow 3.18 caía em `OOMKilled` com os jobs do servidor ligados (`lab-infra` 1a76dd9).

Segunda parte do ensaio, com a rede dos pods pelo proxy da sessão:
- triagem com modelo: 5 alertas assinados, um por regra com fixture, e o modelo `nvidia/nemotron-3.5-bolt-e4b` no NIM (dado D0 sintético, ADR-0009) atrás do Service `ollama`, em `json_object` porque o NIM recusa `json_schema`. Resultado: 5 `Succeeded`, 4 `recommended` com hipóteses e evidência e 1 `output_invalid` que caiu certo em escalate, todos com linha de auditoria e `context_sha256`;
- vuln fixer: `vuln-scan` pelo `CronWorkflow`, `scan` real, `fix` real em 10 min (16 corrigidos, 10 voltaram, como fora do cluster), `publish` em `DRY_RUN` (PR draft montado, nada enviado) e `notify` com o trace_id do scan. O N2 rodou e não mudou nada: o gateway LiteLLM não existe no lab;
- achado e corrigido: o `fix` caía com `KeyError` quando o gancho N2 recebia a prova verde do passo 3 (`agent-workflows` 4b4804b).

| Gate | Estado | Medido | Falta |
| --- | --- | --- | --- |
| G-P0 | parcial, adaptado ao lab | replay-set sintético v1 (55 casos, 5 tipos), runbooks, `allowed-fields.md`, `kill-criteria.md` | assinatura do `kill-criteria.md` (Q-13); baseline de MTTI não medido (sem plantão no lab) |
| G-P1 | pendente | ferramenta completa (`run`, `judge`, `audit`, `canary`, `report`); ensaio no NIM com 5 de 5 casos ok e 0 canários | rodada oficial local (`qwen3:4b`), juiz, auditoria cega, retry, `docs/replay-report.md` |
| G-P2 | sem medição | `lab-infra` como código; ensaio do `make up` em k3d na sessão | `make up`, `check-model.sh`, `footprint.sh` no ultrabook |
| G-P3 | parcial | adapter contra Argo falso: 525 enviados, 0 perdidos, 0 Workflows duplicados, p95 de 2 a 3 ms; roteiro inteiro ensaiado em k3d (5 rajadas de 525, 0 perdidos, 0 duplicados, queda de réplica sem perda, Grafana real assinando; `intake-adapter/docs/g-p3-roteiro.md`); suíte de injeção; template `alert-triage` com testes ponta a ponta sem rede | rajada no cluster (`intake-adapter/docs/g-p3-roteiro.md`), auditoria por execução e canários em pods reais, relatório G-P3 |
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

Antes do G-P3 em cluster: publicar as imagens do adapter, da triagem e do MinIO (ADR-0014). Os usuários de menor privilégio do MinIO já existem (Job `minio-users`).

## G-P5: vuln fixer

Medição sem cluster em `agent-workflows/docs/fix-measurement.md`. O critério "80% de PRs com CI verde" e o `trace_id` ponta a ponta só se medem com os Workflows no Argo e a GitHub App (ou o PAT de 7 dias do ADR-0009).

## Qualidade do código (ADR-0012)

Medido em 2026-12-09, em todos os repositórios com código; o `n2-adapter` em 2026-12-10. Os `demo-*` (Java) ficam fora por serem só alvo de demonstração, por decisão do Rafa. O `triage-contract` só tem schemas.

| Repositório | Testes | CRAP máximo | Duplicação (0,8) | Mutação |
| --- | --- | --- | --- | --- |
| `agent-workflows` | 218 | 9,0 | nenhuma | 0 sobreviventes: fix 145, scan 37, publish 73, notify 8, common 18, triagem 31 |
| `triage-eval` | 329 | 9,3 | nenhuma | 0 sobreviventes (`run.py` 44 de 44 depois do `failed()`) |
| `intake-adapter` | todos os pacotes | 9,0 | o par `FailNext` (fake e memória, 4 linhas cada) | 0 sobreviventes (49 de 49 nos arquivos mudados depois da última rodada) |
| `agent-step-images` (`n2-adapter`) | 19 | 9,0 (antes 12, 11 e 10) | nenhuma | 0 sobreviventes: 56 de 56 (medido em 2026-12-10 numa cópia com o adaptador como `.py`; antes dos testes novos, 39 de 57) |
| `triage-contract` | 86 | sem código | sem código | sem código |

Achado na medição e corrigido: o `n2-adapter` caía com `IndexError` em diff binário (`agent-step-images` 7cd3cbd).
