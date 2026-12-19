# ADR-0026: Deploy do workload de pagamentos no k3s

## Estado

Aceita em 2026-12-19 pelo Rafa. Registra as escolhas do `pay-platform/deploy/`, da onda 2.

## Contexto

A onda 2 criou a base em Kustomize do workload. O plano e a especificação não fixavam vários detalhes, e o sub-agente escolheu cada um. O Rafa pediu que essas escolhas fiquem num ADR.

## Decisão

1. **NATS e PostgreSQL pelos charts oficiais**, chamados pelo Kustomize (`--enable-helm`): NATS 2.15.3 com JetStream e CloudNativePG 0.30.0 (operador 1.31.0). As imagens são as mesmas do compose, fixadas por digest.
2. **Operador numa pasta própria** (`deploy/cnpg`), aplicado antes da base com `--server-side`, porque o `Cluster` depende dos CRDs e do webhook.
3. **Segredos fora do Git:** `secretGenerator` lê `deploy/base/secrets/`, que é ignorada pelo Git e preenchida por `deploy/new-secrets.sh`. Os Secrets ficam sem hash no nome, porque o `Cluster` os cita por nome. Efeito: trocar uma senha não reinicia os pods sozinho.
4. **Um usuário NATS por serviço**, que publica só no que precisa. O `pay_query` não publica. A lista de assuntos `$JS.API.*` ainda precisa de prova em cluster.
5. **PostgreSQL:** banco `app` (o padrão do CNPG), uma instância, 1 GiB. Os papéis saem do `db/roles.sql` no bootstrap, e as senhas entram pelo `managed.roles`. JetStream fica com o PVC padrão do chart, de 10 GiB.
6. **`pay-command-ms` com 2 réplicas** (decisão de 2026-12-16): `FOR UPDATE SKIP LOCKED` e um leitor do SPI por ISPB, no PR #1 do serviço.
7. **`pay-recon-job` como CronJob** a cada 5 minutos, com `backoffLimit: 0`.
8. **`pay-query-ms`** com limite de 1 CPU e 768 MiB, raiz só leitura e NetworkPolicy de egress só para o PostgreSQL, o NATS e o DNS.
9. **Sondas:** cada serviço usa o que já expõe: health gRPC no ledger, actuator no query. Command, spi-sim e risk usam `tcpSocket`, porque a porta só abre depois da migração.
10. **Validação:** `deploy/check.sh` (kustomize, kubeconform `-strict` e helm fixados por sha256) roda no CI do `pay-platform`.

## Consequências

- Subir no k3s do ultrabook exige helm e a ordem do `deploy/README.md`.
- Ainda não há coletor OTLP na base, então os serviços Python reclamam do exportador até a observabilidade (ADR-0018) entrar.
- Nada disto foi provado em cluster. A prova fica para a etapa do ultrabook.
