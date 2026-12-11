# ADR-0008: Executor próprio sobre o Argo, P6 descartado, e avaliador definido pela saída do workflow

## Estado

Aceita em 2026-12-06 (Rafa). Descarta P6 (variante gh-aw), antes "condicional" (D-28), e fecha Q-08 como "não se aplica". A espelhar no Plano Mestre.

## Contexto

P6 testaria um executor de CI nativo (gh-aw no GitHub, GitLab Duo). Esses executores só disparam por evento do repositório ou por workflow de CI. O laboratório quer disparar workflows agênticos por qualquer evento (alerta de Grafana, varredura agendada, webhook) e não ficar preso a um fornecedor de versionamento (regra vendor-free da Fase 1).

## Decisão

- **Executor.** O harness próprio (`agent-step-images`) sobre o Argo Workflows é o executor de todos os workflows agênticos. P6 sai do plano: não é "nenhum por ora", é descartado por vendor lock-in. `docs/poc-gate.md` registra "executor: harness próprio sobre Argo, para todas as classes". Q-08 (licença Copilot) deixa de bloquear.
- **Quem avalia depende da saída do workflow.**
  - Saída em código (correção de vulnerabilidade, de bug, melhoria de performance): o avaliador é o PR. CI verde mais revisão humana; o agente nunca faz merge (D-02, D-31). Vale o critério de G-P5.
  - Saída em texto, sem PR (recomendação de triagem de P1): um modelo juiz diferente do testado, com rubrica fixa, mais auditoria cega do Rafa sobre amostra de 15 de 50 casos. Concordância abaixo de 80% invalida o juiz e o Rafa julga os 50.
- **Melhoria de performance disparada por alerta do Grafana** ainda não tem critério de CI que prove o ganho. Fica fora da PoC; Q-09 (classes de alerta com saída em código) segue aberta e fecha em P1 e E3.

## Consequências

- O `docs/poc-gate.md` pode fechar sem P6.
- Cada novo workflow declara o tipo da sua saída, e com isso o avaliador. Um workflow de código sem teste que o avalie não entra.
- Se um dia houver ganho em usar executor nativo, será nova decisão, com a comparação medida.
