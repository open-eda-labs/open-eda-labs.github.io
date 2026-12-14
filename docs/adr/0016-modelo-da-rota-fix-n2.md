# ADR-0016: Modelo da rota `fix-n2`: MiniMax M3.1 Flash, com Nemotron 3.5 Super de reserva

## Estado

Escolha dos dois modelos aceita pelo Rafa em 2026-12-13. O resto do texto é proposta (Claude, a pedido do Rafa). Emenda o ADR-0006 na linha `fix-n2` da tabela de rotas e no item "Rota `fix-n2`". A espelhar no Plano Mestre.

## Contexto

- O `google/gemma-4-31b-it`, único candidato do ADR-0006, saiu do NIM (HTTP 410).
- O ADR-0006 já dava o critério: rodar as mesmas unidades do N2 e ficar com o modelo que fechar mais unidades com build, testes e re-scan verdes; em empate, o de menor latência.
- Em 2026-12-13, dez modelos do NIM rodaram seis migrações (snakeyaml, h2, xstream, beanutils, configuration2, spring) com o `n2-adapter` real (30 passos, 900 s) e a prova final do passo `fix`. Os quatro melhores rodaram três vezes por caso.

| Modelo | Resolvidos | Duração mediana |
| --- | --- | --- |
| `minimaxai/minimax-m3.1-flash` | 18 de 18 | 194 s |
| `nvidia/nemotron-3.5-super-vl-120b-a12b` | 15 de 18 | 112 s |
| `mistralai/mistral-large-4-1t-a52b` | 14 de 18 | 252 s |
| `nvidia/nemotron-3-ultra-550b-a55b` | 12 de 18 | 136 s |

Os outros seis resolveram 3 de 6 ou menos, numa rodada só.

## Decisão

- **Principal:** `minimaxai/minimax-m3.1-flash`.
- **Reserva:** `nvidia/nemotron-3.5-super-vl-120b-a12b`.
- **Dado:** só D0, como em todo endpoint externo (ADR-0006).
- **Reserva por indisponibilidade (proposta).** O LiteLLM passa à reserva quando a chamada ao principal falha. Uma correção que não fecha não troca de modelo sozinha: no teste, o principal não falhou em nenhum caso, então não há medida de que a reserva ajudaria. O uso da reserva conta como rodada separada (D-40).
- **Teste de tempo limite na `demo-lib` (proposta).** Entra antes de a rota ser ligada (ver Consequências).

## Consequências

- **A prova verde não basta.** Na migração do Spring, 8 patches passaram na prova, e 6 deles perderam o tempo limite de leitura ou esconderam o erro de conexão. Um teste novo na `demo-lib` reprova os 6 e aprova o código atual e os outros 2, ambos do MiniMax. A revisão humana do PR continua obrigatória.
- Os dois modelos estão no NIM: se o NIM cair, caem os dois.
- O ADR-0006 avisa que um provedor de origem chinesa pode ser vetado na proposta à empresa. É o caso da MiniMax; a reserva, da NVIDIA, cobre essa troca, com menos acertos.
- A escolha vale para migração de código causada por troca de versão. A versão em si é fixada por código no passo `fix`, não pelo modelo. Correção de latência (p95, p99), vazão, defeito funcional ou otimização não foi medida.

## Em aberto

- O ADR-0015, ainda proposto, tira o free tier do NIM da cadeia e põe a `fix-n2` num provedor pago. Este ADR escolhe o modelo, não o provedor. Falta o Rafa decidir se a rota fica no NIM.
- Termos do NIM e da MiniMax sobre retenção e treino com os prompts: não verificados.
- O LiteLLM e a rota ainda não existem no cluster. O teste chamou o NIM por um proxy próprio.

## Limites da medição

- Comentários no código de demonstração dão pista da causa em pelo menos quatro dos seis casos. Em código real, a taxa deve ser menor.
- A rodada mais longa do MiniMax levou 720 s dos 900 s permitidos.
- `kimi-k3.1-pro` e `glm-5.3-flash` sofreram com sobrecarga ou lentidão do NIM: o resultado deles não mede só a capacidade.
