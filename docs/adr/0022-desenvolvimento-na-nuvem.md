# ADR-0022: Desenvolvimento pelo Claude na nuvem

## Estado

Aceita pelo Rafa (item 1 das decisões no PROGRESS, junto com o ADR-0019, o ADR-0020 e o ADR-0022).

Proposta de 2026-12-13 (Claude), a pedido do Rafa.

## Contexto

Compilar cinco serviços e rodar o laboratório na mesma máquina disputa memória: a última medição do ultrabook deu 20,4 GB, com teto de 21 GB.

## Decisão

- **Nuvem:** código, testes com contêiner e PR em rascunho.
- **GitHub Actions:** teste de ponta a ponta, contrato e lint.
- **Ultrabook:** k3s, chamadas ao NIM e imagem do `pay-query-ms`, que nunca é publicada.
- **Contrato primeiro:** nenhuma sessão paralela começa antes do merge do contrato.
- **Uma sessão por onda**, com um sub-agente por tarefa e no máximo três ao mesmo tempo.
- **Um repositório por serviço** (decisão do Rafa, 2026-12-14): `pay-command-ms`, `pay-query-ms` (antigo `demo-service`), `pay-ledger-ms`, `pay-risk-ms`, `pay-recon-job` e `pay-spi-sim`. O `pay-platform` guarda contrato, ambiente local, teste de ponta a ponta, deploy e bancada. Cada serviço leva uma cópia do contrato, conferida no CI.
- **CI comum no `.github`:** workflow com dois usos ou mais (`lint`, `contract`, `go`, `python`) mora lá e é só chamado pelos serviços. Rust e Java ficam no próprio repositório.

## Consequências

- Nenhum segredo vai para a nuvem.
- O que não está no GitHub não existe para a sessão: os documentos precisam de push antes.
- Testcontainers e k3d na nuvem não são documentados. A primeira tarefa testa os dois.
- As sessões usam a mesma cota do plano que o uso local.

Detalhes em [plano-nuvem.md](../architecture/alvo/plano-nuvem.md).
