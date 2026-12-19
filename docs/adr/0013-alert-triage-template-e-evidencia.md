# ADR-0013: WorkflowTemplate `alert-triage`: evento normalizado no MinIO, código do replay em produção e coletor falso

## Estado

Aceita em 2026-12-08. O Rafa mandou seguir com a proposta de coletor falso agora e InfluxDB depois. Os itens 1, 2, 4 e 5 são escolhas do Claude, registradas aqui para revisão.

## Contexto

O `intake-adapter` submete o `WorkflowTemplate` `alert-triage` com `event-id`, `dataref` e `traceparent`. O `dataref` aponta para o corpo bruto do Grafana no MinIO. O CloudEvent normalizado, já validado pelo contrato, é montado e descartado: o template teria de refazer a normalização.

O `triage-eval` já monta o prompt (`context.build_messages`), chama o modelo (`llm.Client`) e valida a saída (`run._assemble`). É esse código que o G-P1 mede.

O passo 2 do Plano Mestre coleta evidência por consultas read-only fixas por tipo de alerta. O registro existe (`triage-eval/queries.yaml`, coletores `prometheus`, `loki`, `deploys` e `db`), mas o laboratório ainda não tem cluster nem essas fontes.

## Decisão

1. **Evento normalizado no MinIO.** O adapter grava o CloudEvent normalizado no mesmo bucket, em `events/<sha256 do id>.json`, e passa o parâmetro `event-ref` (`s3://bucket/chave`). O `dataref` continua sendo o corpo bruto. Parâmetro do Workflow segue sendo só chave e referência (D-22).
2. **O código medido é o código que roda.** O `triage-eval` expõe uma função pública `triage(...)` que recebe o evento e a evidência e devolve a recommendation; `run_case` passa a chamá-la. O passo de triagem do template instala o `triage-eval` pinado por commit (`pip install git+…@<sha>`), sem cópia. Se o repositório for privado, o CI do `agent-workflows` precisa de token de leitura; a visibilidade pública já está na lista do Rafa.
3. **Coletor falso agora, InfluxDB depois.** O passo 2 tem uma interface de coletor por `(collector, query_id)`. No laboratório, um coletor de fixtures devolve a evidência de arquivos YAML por `rule_id`. Os coletores reais entram quando o cluster subir, sem mudar os passos.
4. **Quatro passos, uma imagem.** `load` (lê o evento por `event-ref`, valida contra `alert-event`, confere o `rule_id` no registro), `collect`, `triage` e `publish` (valida a recommendation, posta no Slack por incoming webhook com `DRY_RUN`, grava a auditoria). Imagem Python 3.13 enxuta, separada da imagem do vuln fixer, que carrega JDK e Maven.
5. **Dedup e orçamento ficam no adapter.** O passo 1 do plano não repete a dedup (nome do Workflow por hash, ADR-0009) nem os limites (D-21). Regra sem consultas no registro vira recommendation `failed` com `collector_error`.
6. **D2 e D3 nunca chegam ao modelo.** Nenhum passo lê o `dataref`. O modelo recebe só `source`, `id` e `data` sem `rule_name`, como no replay (D-42, D-44).
7. **Sem `WorkflowEventBinding`.** O adapter já submete pela API gRPC do Argo Server (decisão de 2026-12-06).

## Consequências

- O `alert-triage` fica testável sem cluster: evento, fixtures e modelo falsos.
- Mudar o prompt ou a validação no `triage-eval` só chega à produção quando o commit pinado no `agent-workflows` sobe. Isso é deliberado: sobe depois de um G-P1.
- A auditoria do passo 4 é uma linha JSON por execução no log do pod, com `trace_id` e hashes do contexto e da saída (D-12). Um destino durável (MinIO ou MLflow) fica para depois.
- O G-P3 em cluster precisa do bucket com prefixo `events/` e da permissão de leitura do pod de triagem.
