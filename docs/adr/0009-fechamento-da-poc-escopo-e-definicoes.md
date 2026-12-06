# ADR-0009: Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5

## Estado

Aceita em 2026-12-06 (Rafa), na rodada de grilling de 2026-12-03 a 2026-12-06. A espelhar no Plano Mestre. Aceita o ADR-0006 com o corte do item 1.

## Contexto

O Rafa quer fechar a PoC em quatro dias. Faltavam definições de P0, P1, P3 e P5, e `intake-adapter` e `triage-eval` eram só esqueleto.

## Decisão

1. **ADR-0006 aceito, reduzido.** O LiteLLM entra só com a rota `fix-n2`. As rotas `simple`, `internal` e `classify` e o A/B Decision-1.1 contra Switchyard ficam para depois da PoC.
2. **P4 não é feita.** O N2 usa endpoint remoto (`fix-n2`). Q-11 fecha como "8B local não testado para agente de código".
3. **P6 descartada** (ADR-0008).
4. **Modelo do replay de P1.** Primeiro o `qwen3:4b` local (ADR-0004); o Gemma 4 31B no NIM só nos casos que o local falhar, com dado D0 sintético. O relatório traz os dois números.
5. **`docs/kill-criteria.md`.** Útil em 60% ou mais com n de 50 ou mais; abaixo de 30% o programa para; mediana abaixo de 120 s por alerta no modelo local. Assina o Rafa em nome da squad (Q-13).
6. **Catálogo de alertas do replay (D-34, D-35).** Cinco tipos, 10 a 20 casos cada, 50 ou mais no total, todos de falhas que o `demo-service` produz: latência alta, taxa de erro 5xx, saturação de pool, dependência fora do ar, desvio de métrica sem causa. Cada tipo tem runbook e gabarito em JSONL.
7. **Licença e visibilidade.** Repositórios públicos, Apache-2.0. Rulesets da `main` e 2FA ficam como tarefa do Rafa.
8. **GitHub App ou PAT.** A App é o alvo (D-31). Se não existir até o dia 3, vale um PAT fine-grained só nos três repositórios do demo, validade de 7 dias, em Secret, como desvio registrado aqui. O agente continua sem merge.
9. **Corte.** G-P1 (replay, sem cluster) e o código e testes do `intake-adapter` são obrigatórios. G-P3 e G-P5 em cluster rodam em k3s no ultrabook, ou em k3d descartável, se houver tempo. Sem cluster, `docs/poc-gate.md` registra "parcial" e lista o que ficou sem medição.
10. **`docs/allowed-fields.md`** é a tabela derivada de `data` em `schemas/alert-event.yaml` (D0 e D1). Payload bruto, labels livres e annotations nunca vão ao modelo. Um teste no `triage-contract` falha se `data` ganhar campo fora da lista.
11. **Dedup e retry do intake.** O nome do Workflow é o hash de `source` e `id`; colisão de nome no Argo é duplicata e o adapter responde 200. Falha ao despachar vira 5xx, para o emissor tentar de novo. O código exato do Argo em colisão é "Não verificado" e o teste de P3 o mede.
12. **Payload bruto (`dataref`).** MinIO de 1 pod no `lab-infra`, versão pinada por digest, credencial em Secret, bucket `alert-payloads`. O contrato 0.1.0 não muda.
13. **Teste de rajada de P3.** 500 eventos em 10 s, 20% de duplicatas exatas, 5% de entregas repetidas depois de falha simulada do Argo. Critérios: 0 evento perdido, 0 Workflow duplicado, p95 de despacho abaixo de 2 s. Gerador em Python no `intake-adapter`.
14. **Juiz do replay.** Modelo diferente do testado, rubrica fixa, auditoria cega de 15 casos (ADR-0008).

## Consequências

- O `lab-infra` ganha MinIO e, depois, o LiteLLM só com `fix-n2`.
- O Plano Mestre precisa de: D-45 (ADR-0001), P4 e P6 marcadas como não feitas e descartada, Q-08 e Q-11 respondidas, ADRs 0004 a 0009.
- O risco principal é o ultrabook não estar de pé no dia 1, o que deixa G-P3 e G-P5 sem medição.
