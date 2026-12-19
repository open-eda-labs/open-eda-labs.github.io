# Agentes por linguagem, banco e mensageria

**Estado:** proposta de 2026-12-13, à espera do aceite do Rafa. Em 2026-12-19, os passos 1 a 3 da ordem (só a triagem) foram construídos na tarefa 7 do plano da nuvem, em PR; fixer e D-29 sem mudança.

**Em uma frase:** nenhum agente novo por tecnologia. O que muda por tecnologia vira dado (pacote de consultas e instruções) ou adaptador pequeno, nunca um agente novo.

Um gatilho diferente pode pedir outro agente: a correção de falha de CI está em [ci-fixer.md](ci-fixer.md) e usa os mesmos comandos de prova.

## Por que não um agente por tecnologia

Um incidente atravessa camadas. Extrato atrasado pode ser Java lento, fila cheia ou trava no banco. Um agente só de Java acharia sempre um problema de Java. Além disso, seis agentes seriam seis prompts para medir e manter.

## Como está hoje (lido no código)

| Agente | Limite atual | Onde |
|---|---|---|
| Triagem | As consultas dependem só da regra do alerta, e os textos supõem JVM e HikariCP | `triage-eval/queries.yaml` |
| Triagem | O coletor lê arquivos fixos, não telemetria | `steps/triage/collect.py` |
| Triagem | **O modelo não recebe o runbook.** Vê só o alerta, a evidência e um prompt genérico, sem as causas e ações esperadas | `context.py`, `build_messages` |
| Vuln fixer | Três repositórios fixos e comandos só do Maven | `steps/fix/fix.py` |
| Vuln fixer | O contrato só aceita `ecosystem: Maven` e pacote no formato `grupo:artefato` | `triage-contract`, `alert-event.yaml` |
| Vuln fixer | Corrige dependência. Defeito ou falha no código próprio está fora (nível N3) | `recommendation.yaml` |

O runbook ausente pode explicar parte do resultado do G-P1: causa certa em 45 de 45, mas ação aceita em 22 de 45. É hipótese, ainda não medida.

## Um pacote por tecnologia, três usos

No diagrama é uma faixa só, `Tech packs`. Cada pacote tem até três partes, e cada agente lê a sua:

| Parte | Quem usa |
|---|---|
| consultas, causas e ações | triagem |
| subir versão e testar | vuln fixer |
| repetir o CI (mesmo comando de teste) | CI fixer |

## Triagem: pacotes por tecnologia

O alerta escolhe o **sintoma** (latência, erro, fila, dinheiro). O serviço escolhe os **pacotes**. Um pacote é um arquivo YAML com consultas fixas, causas prováveis e ações aceitas.

| Pacote | Evidência | Causas que ele ajuda a separar |
|---|---|---|
| `http` | taxa, erros e duração por rota | carga maior ou serviço pior |
| `go` | memória e CPU do runtime, comandos em voo | vaga da janela não devolvida |
| `jvm` | heap, pausa de GC, threads, pool de conexões | GC, pool cheio |
| `rust` | duração por comando, espera por trava | trava global. O runtime não tem métrica padrão: o serviço precisa expor |
| `python` | coletas de GC, notas `degraded` | erro engolido que vira nota zero |
| `postgresql` | travas, deadlocks, consultas mais pesadas, conexões | trava, consulta lenta, conexão presa |
| `nats` | mensagens pendentes, não confirmadas e reentregues | consumidor lento, mensagem inválida em laço |
| `money` | diferença do `pay-recon-job`, idade da reserva e do outbox | falha silenciosa |

**Regras**

- **Sem configuração por serviço.** O SDK do OpenTelemetry já marca a linguagem (`telemetry.sdk.language`). Banco e mensageria saem dos atributos `db.system.name` e `messaging.system`. Código decide o pacote, não o modelo.
- **No máximo 12 evidências por alerta.** Acima disso, o pacote do sintoma tem prioridade.
- **O modelo recebe as causas e ações do pacote.** É a mudança mais barata e vem primeiro.
- **Dinheiro nunca é decisão do modelo.** Alerta do pacote `money` sai sempre como `escalate`, imposto por código.

**O que falta na telemetria**

- PostgreSQL: o Collector instalado (`collector-k8s`) não traz o receptor `postgresql`. É preciso a imagem `contrib`. As consultas pesadas exigem `pg_stat_statements`.
- NATS: exportador oficial para Prometheus. O nome da métrica muda conforme o prefixo, então confira no `/metrics` antes de criar alerta.
- As convenções de runtime do OpenTelemetry ainda estão em desenvolvimento: fixe a versão.

## Fixer: três tipos de correção

| Tipo | Começa em | Quem corrige | Estado |
|---|---|---|---|
| 1. Versão | varredura | código, sem modelo | pronto só para Maven |
| 2. Versão que quebra o código | tipo 1 vermelho | modelo | pronto só para Java |
| 3. Código próprio: bug, desempenho ou falha de segurança | triagem com ação `review_pr`, **aprovada por uma pessoa** | modelo | novo |

### Gatilho do vuln fixer: cron, Dependabot ou os dois

| Modo | Como liga | Quando usar |
|---|---|---|
| `cron` (padrão) | `CronWorkflow` ativo, todo dia às 03:17 UTC | funciona hoje, sem porta pública |
| `dependabot` | `CronWorkflow` com `suspend: true` e evento `dependabot_alert` ligado na GitHub App | aviso rápido, depende do Funnel |
| os dois | ambos ativos | o recomendado quando o Funnel existir |

- **Sem código de configuração.** São dois interruptores que já existem: o `suspend` do Argo, no overlay do Kustomize, e a inscrição no evento da App.
- **O Dependabot só dá a partida.** O alerta dispara o mesmo `vuln-scan`, e o OSV-Scanner continua dizendo o que está vulnerável. Contrato, `fix` e PR não mudam.
- **Para isso,** o corpo do `vuln-scan` vira `WorkflowTemplate`, e o `CronWorkflow` só aponta para ele.
- **Só `created`, `reopened` e `reintroduced` disparam.** O nome do Workflow leva repositório e hora: cem alertas juntos viram uma execução. Alerta que chega depois, na mesma hora, espera o cron. É mais um motivo para usar os dois.
- **Alerta que o OSV não confirma** fica registrado na auditoria e não gera PR.
- **Permissão extra na App:** `Dependabot alerts`, leitura. Os PRs automáticos do Dependabot (`security updates`) ficam desligados, para não haver dois robôs corrigindo a mesma coisa.

**Estado real em 2026-12-13:** os alertas estão ligados nos três repositórios Java, mas há **zero alertas**. O `demo-parent` declara `log4j-core` 2.14.1 na `main`, e o nosso scan achou 95 avisos em 26 pacotes. O grafo de dependências do `demo-parent` está vazio pela API. A causa não foi confirmada: pode ser o grafo desligado.

**Limites do Dependabot:** olha só a branch padrão e só avisos revisados pelo GitHub. A documentação não diz como trata versão herdada de um parent, que é o nosso caso no Java. Também não encontrei cobertura de imagem de contêiner, como PostgreSQL e NATS.

### Adaptador por ecossistema

Cada adaptador responde quatro perguntas. O resto (bisseção, prova, PR) continua igual.

| | Arquivo lido | Subir versão | Provar |
|---|---|---|---|
| Java | `bom.json` | `versions-maven-plugin` no parent | `mvn verify` |
| Go | `go.mod` | `go get` e `go mod tidy` | `go test -race ./...` |
| Rust | `Cargo.lock` | `cargo update`; major no `Cargo.toml` | `cargo test` |
| Python | `uv.lock` | `uv lock --upgrade-package` | `uv run pytest` |

- **A detecção já funciona.** Testei o OSV-Scanner 2.7.1 da nossa imagem com um pacote vulnerável em cada formato: achou nos três. O `osv-scanner fix`, porém, só cobre npm e Maven, por isso o adaptador.
- **Aviso só `RUSTSEC` ou `GO`, sem CVE nem GHSA, hoje é descartado** por `scan.py`. Precisa entrar no contrato.
- **A regra de ouro (parent, lib, serviço) é só do Java.** Nos outros, o fix nasce no próprio serviço.
- **PostgreSQL e NATS são imagens, não código.** Correção é trocar o digest e rodar o fluxo de pagamento. Troca de versão maior do PostgreSQL fica com uma pessoa.

### Tipo 3: instruções por tecnologia

| Tecnologia | O que a instrução exige | Prova extra |
|---|---|---|
| Go | liberar recurso em todo caminho de erro | `-race` e carga com erro |
| Rust | não segurar trava durante gravação | conta bloqueada não atrasa as outras |
| Java | convenção do Spring antes de código manual | mesma leitura final ao reler os eventos |
| Python | exceção nunca vira valor válido | falha forçada gera `degraded` |
| PostgreSQL | migração que só acrescenta; índice sem travar a tabela | plano da consulta antes e depois |
| NATS | confirmar só depois do commit; limite de reentrega | queda no meio do lote |

O ambiente do segundo teste (`bench/`) já faz o trabalho central: agente isolado, concorrência e prova oculta. O tipo 3 reaproveita essa base.

**Limite honesto:** varredura não encontra falha de regra, como ver o extrato de outra conta. Nesses casos, quem detecta é teste ou revisão, e o fixer corrige.

## Ordem

1. Mandar causas e ações do runbook ao modelo.
2. Coletor real: Prometheus, Loki e Jaeger no lugar dos arquivos fixos.
3. Pacotes `postgresql`, `nats` e `money`.
4. Pacotes das linguagens.
5. Adaptadores Go, Python e Rust.
6. Tipo 3, depois do resultado do segundo teste.

## Como medir

- **Não use o replay v1 para provar o passo 1.** O gabarito dele saiu dos mesmos runbooks: dar o runbook ao modelo seria dar a resposta.
- **Replay v2:** casos gerados pelos defeitos plantados, com telemetria real gravada. A resposta certa é o defeito que foi ligado.
- **Comparação:** mesmo modelo e mesmos casos, com e sem pacote. Pacote que não melhora sai.

## Decisões do Rafa

1. Abrir o fixer para Go, Rust e Python. Muda a D-29, que hoje diz só Maven.
2. Criar o tipo 3, com aprovação humana antes de o agente começar.

## Fontes

- [Dependabot: alertas](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts)
- [Webhook `dependabot_alert`](https://docs.github.com/en/webhooks/webhook-events-and-payloads#dependabot_alert)
- [Ecossistemas do grafo de dependências](https://docs.github.com/en/code-security/reference/supply-chain-security/dependency-graph-supported-package-ecosystems)

- [OSV-Scanner: correção guiada](https://google.github.io/osv-scanner/experimental/guided-remediation)
- [OpenTelemetry: métricas de runtime](https://opentelemetry.io/docs/specs/semconv/runtime/)
- [Collector: receptor PostgreSQL](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/postgresqlreceiver)
- [NATS: saúde do JetStream](https://docs.nats.io/learn/monitoring/jetstream-health)
- [NATS: Prometheus](https://docs.nats.io/learn/monitoring/prometheus-and-dashboards)
