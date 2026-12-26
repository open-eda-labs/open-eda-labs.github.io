# ADR-0019: Workload de pagamentos instantâneos com CQRS e duas sagas

## Estado

Aceita pelo Rafa (item 1 das decisões no PROGRESS, junto com o ADR-0019, o ADR-0020 e o ADR-0022).

Proposta de 2026-12-13 (Claude). O Rafa definiu o domínio (pagamentos, inspirado no Banco Central), as linguagens, gRPC bidirecional, NATS, REST na borda, CQRS e as sagas orquestrada e coreografada. O desenho abaixo espera o aceite.

## Contexto

Os serviços de demonstração eram simples demais para gerar telemetria e defeitos realistas. Uma revisão KISS/YAGNI do primeiro desenho achou 14 furos de correção e cortou peças sem uso.

## Decisão

- **Serviços:** `pay-command-ms` e `pay-spi-sim` (Go), `pay-ledger-ms` (Rust), `pay-risk-ms` e `pay-recon-job` (Python), `pay-query-ms` (Java) no lado da consulta.
- **CQRS:** comando no `pay-command-ms`; consulta no `pay-query-ms`, montada só por eventos. A leitura nunca decide dinheiro.
- **Saga orquestrada** no envio do pagamento. **Saga coreografada** na devolução recebida.
- **Um stream bidirecional só**, entre `pay-command-ms` e `pay-ledger-ms`. O `pay-risk-ms` usa gRPC simples: é uma pergunta com uma resposta.
- **Outbox** no `pay-command-ms` e no `pay-ledger-ms`.
- **Falta de resposta nunca é recusa**, nem no SPI simulado nem no `pay-ledger-ms`.
- **Código principal correto.** Os defeitos ficam em patches separados: cinco falhas silenciosas, três de desempenho e quatro vulnerabilidades que trocar versão não resolve.

## Consequências

- São dados sintéticos. O sistema não se conecta ao SPI e não é homologado.
- O stream não é obrigatório: gRPC simples resolveria. Ele fica pelo limite de comandos em voo, e o ganho só será afirmado se medido.
- `pay-recon-job` lê todos os esquemas do banco, sem escrever. É a única exceção ao isolamento.
- Falhas de segurança plantadas nunca ficam acessíveis fora de um namespace isolado.
