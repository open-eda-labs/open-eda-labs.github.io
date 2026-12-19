# ADR-0025: Definição de "gRPC simples" na comparação com o stream do ledger

## Estado

Aceita em 2026-12-19 pelo Rafa. Vale para a tarefa 5 do plano da nuvem.

## Contexto

O plano pede para comparar o stream `LedgerService.Execute` com gRPC simples. O contrato só tem a chamada bidirecional e não muda.

## Decisão

- **gRPC simples:** uma operação por chamada. A chamada abre o stream, manda 1 comando, lê 1 resposta e fecha, com 32 chamadas em voo numa conexão.
- **Stream:** um stream só, com até 32 comandos em voo. O próximo comando sai quando volta uma resposta.
- Os dois modos usam a mesma carga, o mesmo ledger, o mesmo banco e o mesmo cliente (`pay-platform/bench/ledger-stream/load.py`). A latência é medida por comando.
- Depois de cada rodada, o recon confere as seis regras.

## Consequências

- O resultado de 2026-12-18 (tabela em `pay-platform/docs/PROGRESSO.md`) fica como medida de referência. A diferença entre os modos ficou dentro do ruído entre rodadas, então o valor do stream é limitar o que está em voo, não a vazão.
- O ghz não serve para o stream, porque não respeita a janela.
