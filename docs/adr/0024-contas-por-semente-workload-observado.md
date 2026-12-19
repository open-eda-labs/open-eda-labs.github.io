# ADR-0024: Contas nascem por semente; o workload imita um pagamento instantâneo observado

## Estado

Aceita em 2026-12-19 pelo Rafa. Complementa o ADR-0019.

## Contexto

O workload de pagamentos não tem rota para abrir conta nem para pôr saldo. Os testes de ponta a ponta, de quedas e de carga da onda 2 criam as contas por SQL no esquema `ledger`. A contrapartida vai para uma conta interna (`internal:e2e-funding`, `internal:bench-funding`), e assim a transação soma zero.

## Decisão

- O objetivo é imitar um workload de pagamento instantâneo observado, não ser um banco.
- Abertura de conta e aporte de saldo ficam fora do escopo. Conta e saldo nascem por semente: SQL ou fixture, com contrapartida numa conta interna `internal:*`, para valerem as regras 1 e 3 do recon.
- Nenhum serviço ganha rota de cadastro.

## Consequências

- Os testes da onda 2 já seguem a decisão e não mudam.
- Carga e bancada semeiam as contas do mesmo jeito.
- O que vale medir e observar é o caminho do pagamento: comando, saga, ledger, SPI, leitura e recon.
