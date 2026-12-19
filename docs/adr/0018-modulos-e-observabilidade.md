# ADR-0018: Módulos plugáveis e pilha de observabilidade

## Estado

Aceita em 2026-12-13 (Rafa). Emenda o ADR-0006 no roteador de modelos hospedados. A espelhar no Plano Mestre.

## Contexto

A triagem foi medida só com evidência sintética. Para receber telemetria real, o laboratório precisa de bancos de métricas, logs e traces, e de partes que possam ser ligadas e desligadas conforme a máquina.

## Decisão

- **Métricas:** Prometheus é o único banco de métricas. O InfluxDB sai.
- **Logs:** Loki.
- **Traces:** Jaeger, atrás do OpenTelemetry Collector.
- **Mensageria:** NATS JetStream.
- **Roteamento de modelos hospedados:** regra fixa no LiteLLM, sem modelo roteador. O `pplx-decider-v1.3`, escolhido antes para o lugar do Decision-1.1, saiu em 2026-12-13 por decisão do Rafa: cada uso já tem modelo definido. Pode voltar sob a condição de medição do ADR-0006. O Switchyard fica para o roteamento local.
- **Módulos:** workload, observabilidade, intake, gateway, inferência e agentes são ligados e desligados em separado.
- **Onde roda:** validação no ultrabook agora; desktop com RTX 3060 depois, por Tailscale. Sem AWS.

## Consequências

- Collector, Jaeger e Loki já estão no k3s do ultrabook. O fluxo de dados lá dentro ainda não foi provado.
- O Jaeger 2.23.0, que está no k3s, não funciona bem com a busca do Grafana atual. A 2.20.0 passou no teste local.
- O Collector instalado não traz o receptor do PostgreSQL: será preciso a imagem `contrib`.

## Em aberto

- Data de retirada do InfluxDB.
- Ajuste dos datasources do Grafana, que edita um objeto existente.
