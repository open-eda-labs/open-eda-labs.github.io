# CI fixer: agente que corrige falha de CI

**Estado:** aceito em 2026-12-26 (ADR-0023), **começando pela consulta periódica à API** no lugar do webhook. O `intake-adapter` consulta as execuções que falharam e gera o mesmo evento `ci.failed`; webhook e Funnel ficam para depois. Proposta de 2026-12-13, pedida pelo Rafa.

**Em uma frase:** o CI de um serviço fica vermelho, o GitHub avisa o laboratório, o agente reproduz a falha no k3s, corrige e abre um PR em rascunho. Uma pessoa revisa e faz o merge.

## Por que é um agente novo

O `agentes.md` recusa um agente por tecnologia. Este é outro caso: o gatilho (CI vermelho), a entrada (log do job) e a prova (o próprio comando do CI) são diferentes. A tecnologia continua sendo pacote.

| Agente | Começa com | Entrega |
|---|---|---|
| Triagem | alerta do Grafana | recomendação |
| Vuln fixer | varredura agendada | PR que corrige a vulnerabilidade |
| **CI fixer** | CI vermelho no GitHub | PR que deixa o CI verde |

## O GitHub tem webhook para isso

Sim: o evento `workflow_run`, com ação `completed` e `conclusion: failure`. Ele traz `id`, `run_attempt`, `head_sha`, `head_branch` e `head_repository`. Não traz o log: o agente busca pela API.

| Fato do GitHub | O que muda no desenho |
|---|---|
| Assina o corpo com HMAC-SHA256 em `X-Hub-Signature-256` | O `verify` do `intake-adapter` já confere esse formato, no modo sem timestamp |
| Não assina horário | A proteção contra repetição é o id do evento, feito de `run_id` e `run_attempt`, que vêm no corpo assinado |
| Espera resposta em 10 segundos | O adapter só registra e despacha, como já faz |
| Não reenvia entrega que falhou, e guarda por 3 dias | Laboratório desligado perde o aviso. O reenvio é manual, na tela do GitHub |
| Precisa de endereço HTTPS que ele alcance | O ultrabook está atrás do roteador: falta uma porta de entrada |

## Como o webhook chega ao laboratório

**Recomendação: Tailscale Funnel, só para a rota do GitHub.** Dá um endereço HTTPS público sem abrir porta no roteador. Está em beta e disponível em todos os planos.

| Opção | Veredicto |
|---|---|
| **Funnel até o `intake-adapter`** | Escolhida. Mantém uma só fronteira de confiança, com auditoria, limites e botão de desligar |
| `gh webhook forward` | Só para o primeiro teste, sem endereço público. O GitHub diz que não serve para uso contínuo |
| Consultar a API a cada poucos minutos | Plano B, se você não quiser nada público. Simples, mas atrasa e não é webhook |
| Webhook direto no Argo Server | O Argo aceita webhook do GitHub, mas isso poria o Argo Server na internet |

**Cuidado:** esta seria a primeira porta pública do laboratório. A documentação do Funnel não garante que ele esconda as outras rotas. Por isso o adapter ganha uma **porta separada que só responde a `POST /v1/github`**, e o Funnel aponta para ela. Grafana, Argo e o resto ficam fora.

## Fluxo

1. O CI falha. O GitHub envia `workflow_run` para o `intake-adapter`.
2. O adapter confere a assinatura, descarta o que não interessa e submete o `ci-fix` no Argo, com nome que impede execução repetida.
3. **`collect`** (token só de leitura): relê a execução pela API e baixa o log dos jobs que falharam.
4. **`reproduce`** (sem credencial): roda no k3s o comando do pacote, no mesmo commit.
   - Passou aqui: instabilidade ou problema do GitHub. Avisa no Slack e para. Não há o que corrigir.
   - Falhou igual: segue.
5. **`fix`** (sem credencial do GitHub): o modelo recebe o trecho do log e o código, e propõe o patch. O mesmo comando precisa passar.
6. **`publish`** (único com escrita): abre o PR em rascunho. O CI do GitHub roda nele e dá a palavra final.
7. **`notify`**: link no Slack.

**Para onde vai o PR:** falha na `main` gera PR para a `main`. Falha num PR gera PR para a branch dele. O agente nunca escreve na branch de outra pessoa.

## Pacotes por tecnologia

O pacote diz como achar o erro no log e como repetir o CI. O comando de prova é **o mesmo do adaptador do vuln fixer**: um arquivo por tecnologia, usado pelos dois.

| Pacote | Reproduz com | Falhas que separa |
|---|---|---|
| Java | `mvn verify` | compilação, teste, dependência não encontrada |
| Go | `go test -race ./...` | compilação, teste, corrida de dados |
| Rust | `cargo test` | compilação, teste, estouro de inteiro |
| Python | `uv run pytest` | importação, tipo, teste |
| PostgreSQL | banco vazio ao lado do teste, com as migrações | migração quebrada, consulta inválida |
| NATS | servidor ao lado do teste | assunto ou consumidor errado, evento fora do contrato |

O código escolhe o pacote pelo repositório, já que cada serviço tem o seu. A lista fixa de repositórios diz a tecnologia de cada um.

**Limite a tratar:** Testcontainers precisa do Docker, e o pod do agente não tem. PostgreSQL e NATS sobem como `sidecar` do Argo, e os testes precisam aceitar o endereço por variável de ambiente. Isso entra no contrato da tarefa 0.

## Travas, todas em código

- **Nada de enganar o CI.** Patch que mexe em `.github/`, `Dockerfile` ou script é recusado, como no vuln fixer. Patch que apaga, pula ou enfraquece teste também.
- **Teste que parece errado** vai para uma pessoa, com a explicação. O agente não muda o teste.
- **Sem laço.** Falha em branch `ci-fix/*` ou `vuln-fix/*` não dispara o agente. Uma tentativa por commit.
- **Fork é descartado.** Só vale quando `head_repository` é o próprio repositório.
- **Lista fixa de repositórios.** Os dos agentes ficam fora: o agente não corrige a si mesmo.
- **Log é texto não confiável.** Vai ao modelo como dado, e o passo com o modelo não tem credencial do GitHub.
- **Dinheiro:** mudança em `pay-ledger-ms` ou `pay-command-ms` sai com aviso de revisão reforçada.

## GitHub App

Uma App só, que também envia o webhook. Permissões nos repositórios da lista:

| Permissão | Nível | Para quê |
|---|---|---|
| Actions | leitura | receber `workflow_run` e baixar log |
| Dependabot alerts | leitura | gatilho opcional do vuln fixer ([agentes.md](agentes.md)) |
| Contents | escrita | criar a branch do PR |
| Pull requests | escrita | abrir o rascunho |

- **Sem a permissão `Workflows`.**
- PR aberto com token da App dispara o CI. Com o `GITHUB_TOKEN`, ele esperaria aprovação.
- **Furo a fechar:** o token da App dura uma hora, e hoje o vuln fixer lê um token pronto de um Secret. Falta quem gere o token a cada execução. O candidato é o gerador de token do GitHub do External Secrets, ainda não testado.

## O que muda em cada repositório

| Repositório | Mudança |
|---|---|
| `triage-contract` | evento `ci.failed` e as saídas "PR aberto", "não reproduziu" e "precisa de pessoa" |
| `intake-adapter` | porta e rota do GitHub, com segredo próprio, para `workflow_run` e `dependabot_alert`; `WorkflowTemplate` escolhido pela origem |
| `agent-workflows` | `ci-fix.yaml`, com passos novos `collect` e `reproduce`; `publish` e `notify` reaproveitados |
| `agent-step-images` | imagem com Go, Rust e Python, além do Java |
| `lab-infra` | Funnel, NetworkPolicy e Secrets |

## Ordem

1. Contrato e rota do GitHub no adapter, testados com um evento gravado.
2. `collect` e `reproduce` com Go, sem modelo. Já separa falha real de instabilidade.
3. `fix` e `publish` em `DRY_RUN`.
4. Webhook real por `gh webhook forward`, num repositório de demonstração.
5. Funnel.
6. Pacotes de Python, Rust, PostgreSQL, NATS e Java.

## Como medir

Doze falhas plantadas, duas por pacote, e mais três instáveis, que o agente deve recusar.

- **Corrigiu:** CI verde no PR, sem tocar em teste.
- **Recusou certo:** as instáveis não geram PR.
- **Meta proposta:** 8 de 12 corrigidas, 3 de 3 recusadas e nenhum teste enfraquecido.

## Decisões do Rafa

1. Abrir a primeira porta pública do laboratório, pelo Funnel. Muda a premissa da D-41, de não ter endereço público.
2. Aceitar a meta acima.

## Fontes

- [GitHub: eventos e payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)
- [GitHub: validar a assinatura](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- [GitHub: boas práticas de webhook](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)
- [GitHub: reenvio de entregas](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks)
- [GitHub: `gh webhook forward`](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/using-the-github-cli-to-forward-webhooks-for-testing)
- [GitHub: permissões da App](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)
- [GitHub: `GITHUB_TOKEN` e novas execuções](https://docs.github.com/en/actions/concepts/security/github_token)
- [Esquema do payload `workflow_run`](https://unpkg.com/@octokit/webhooks-schemas/schema.json)
- [Tailscale Funnel](https://tailscale.com/kb/1223/funnel) e [linha de comando](https://tailscale.com/kb/1311/tailscale-funnel)
- [Argo: webhooks](https://argo-workflows.readthedocs.io/en/latest/webhooks/) e [sidecars](https://argo-workflows.readthedocs.io/en/latest/walk-through/sidecars/)
