# ADR-0011: Identificadores de código são D0; anonimizar só dado pessoal ou de cliente

## Estado

Aceita em 2026-12-08 (Rafa), no design do replay de P1. Refina D-42. A espelhar no Plano Mestre.

## Contexto

D-42 põe "hostnames, topologia, filas, configs não secretas" em D1, que só vai a modelo interno ou a endpoint com contrato. Lido ao pé da letra, `service` e `environment` do `alert-event` seriam D1 e não poderiam ir ao NIM, nem para o modelo de reserva nem para o juiz de P1.

## Decisão

1. Nome de serviço, de ambiente, de regra, de métrica e demais identificadores de código são D0: podem ir a qualquer modelo sancionado.
2. O que exige anonimização antes de chegar ao modelo é dado pessoal ou de cliente: CPF, CNPJ, telefone, nome de cliente, e-mail e afins (D2). D3 continua sem sair nunca.
3. No `alert-event`, `service` e `environment` são D0. `rule_name` não vai ao modelo por outro motivo: é texto do emissor e superfície de injeção (D-44).

## Consequências

- `docs/allowed-fields.md` do `triage-contract` registra esses campos como D0.
- D1 segue valendo para o que é de fato interno e sensível de infraestrutura (hostname real, topologia de rede, filas, configuração).
- O detector de D-43 continua sendo o lugar que mascara D2 e bloqueia D3 antes de publicar.
