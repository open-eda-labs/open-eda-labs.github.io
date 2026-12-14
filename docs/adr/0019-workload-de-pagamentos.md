# ADR-0019: Workload de pagamentos instantâneos com CQRS e duas sagas

## Estado

Proposta de 2026-12-13 (Claude). O Rafa definiu o domínio (pagamentos, inspirado no Banco Central), as linguagens, gRPC bidirecional, NATS, REST na borda, CQRS e as sagas orquestrada e coreografada. O desenho abaixo espera o aceite.

## Contexto

Os serviços de demonstração eram simples demais para gerar telemetria e defeitos realistas. Uma revisão KISS/YAGNI do primeiro desenho achou 14 furos de correção e cortou peças sem uso.

## Decisão

- **Serviços:** `payments` e `spi-sim` (Go), `ledger` (Rust), `risk` e `recon` (Python), `demo-service` (Java) no lado da consulta.
- **CQRS:** comando no `payments`; consulta no `demo-service`, montada só por eventos. A leitura nunca decide dinheiro.
- **Saga orquestrada** no envio do pagamento. **Saga coreografada** na devolução recebida.
- **Um stream bidirecional só**, entre `payments` e `ledger`. O `risk` usa gRPC simples: é uma pergunta com uma resposta.
- **Outbox** no `payments` e no `ledger`.
- **Falta de resposta nunca é recusa**, nem no SPI simulado nem no `ledger`.
- **Código principal correto.** Os defeitos ficam em patches separados: cinco falhas silenciosas, três de desempenho e quatro vulnerabilidades que trocar versão não resolve.

## Consequências

- São dados sintéticos. O sistema não se conecta ao SPI e não é homologado.
- O stream não é obrigatório: gRPC simples resolveria. Ele fica pelo limite de comandos em voo, e o ganho só será afirmado se medido.
- `recon` lê todos os esquemas do banco, sem escrever. É a única exceção ao isolamento.
- Falhas de segurança plantadas nunca ficam acessíveis fora de um namespace isolado.
