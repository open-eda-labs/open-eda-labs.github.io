# ADR-0027: O fixer entrega a correção e o teste que faltava

## Estado

Aceita em 2026-12-19 pelo Rafa. Vale para o fixer disparado pelo Argo Workflows (`agent-workflows`) e para a bancada (`pay-platform/docs/bancada.md`).

## Contexto

Em quatro casos da bancada (3, 4, 6 e 9), o defeito só passa despercebido porque o teste que o pegaria não existe. O patch do defeito remove esse teste, ou a checagem dele. Na vida real é igual: o defeito chega à produção porque faltou o teste.

## Decisão

- A falta do teste específico faz parte do defeito. O `defect.patch` remove o teste e a bancada aceita isso.
- A correção disparada pelo Argo Workflows entrega duas coisas: a correção e o teste que faltava, que barra a causa e não só o sintoma.
- Antes de abrir o PR em rascunho para a revisão humana, o fluxo roda o teste novo. Ele precisa falhar sem a correção e passar com ela. Também roda os testes visíveis, que precisam passar.
- O PR mostra as duas saídas do teste novo, a vermelha e a verde. Sem elas, o fluxo não abre o PR.
- O agente continua sem fazer merge (D-02, D-31).

## Consequências

- **Na bancada,** uma rodada só conta como corrigida se o teste novo do agente falha no código com defeito e passa com a correção dele, e se o teste oculto passa.
- **No `agent-workflows`,** o passo de correção ganha a prova do teste, vermelho e depois verde, antes do passo que abre o PR. A implementação entra com o fixer por tecnologia (ADR-0021, onda 4).
- **Vale também para o vuln fixer,** quando a correção muda código além da versão. Só trocar a versão continua provado por re-scan, build e testes (ADR-0005).
