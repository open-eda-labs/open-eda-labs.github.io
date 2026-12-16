# ADR-0015: Upstreams do gateway: vLLM na RTX 3060, um provedor hospedado pago e a OpenRouter de reserva; o free tier do NIM sai da cadeia

## Estado

Proposta em 2026-12-10 (Claude, a pedido do Rafa). Ajustada em 2026-12-16 pela decisão do Rafa: o vLLM roda dentro do k3s do desktop, na RTX 3060 (opção B abaixo). Completa o ADR-0006, que deixou para uma decisão nova a passagem a um endpoint pago ("Sem fallback pago automático: passar a um endpoint pago pede decisão nova"). A espelhar no Plano Mestre se aceita.

## Contexto

- **O free tier do NIM ficou instável para o laboratório.** O `google/gemma-4-31b-it` da rota `fix-n2` responde HTTP 410 (fim de vida em 2026-11-24). O `gemma-3-12b-it` e o `gemma-3-4b-it` aparecem em `/models`, mas respondem 404 para a conta (conferido em 2026-12-10). O juiz `mistral-large-4` estoura 180 s. O Rafa considera o free tier instável demais para a demonstração.
- **A saída estruturada não é motivo para trocar de provedor.** O HTTP 400 do `json_schema` no NIM vinha do look-around nos `pattern` do contrato, não do free tier. Desde o `triage-eval` b52b88f, o `response_format` leva o schema da saída sem `pattern`, e as regex do contrato valem na validação da resposta. Isso foi conferido em três motores:
  - llguidance (NIM): 5 de 5 `recommended` com o `nemotron-3.5-bolt-e4b`;
  - xgrammar (padrão do vLLM): compila;
  - llama-server `b12973` (Ollama v0.40.21): 0 JSON inválidos em 24 gerações.

  Qualquer provedor com `json_schema` ou `json_object` serve.
- **NIM pago.** Há dois caminhos. O primeiro é o self-host do contêiner NIM, gratuito pelo NVIDIA Developer Program só para desenvolvimento, teste e pesquisa (até 16 GPUs); produção pede NVIDIA AI Enterprise, cerca de US$ 4.500 por GPU por ano, com avaliação de 90 dias. O segundo são parceiros que hospedam modelos e cobram por token, como DeepInfra, Together, DigitalOcean, Bitdeer e GMI. O build.nvidia.com em si só tem o free tier.
- **Hardware.** O notebook roda WSL2 com uma RTX 4070 de 8 GB. Pelo ADR-0006, o vLLM precisa de GPU em Linux nativo; o desktop com a RTX 3060 de 12 GB pela tailnet é o candidato (Q-10). Decisão do Rafa em 2026-12-16: opção B, o desktop roda o k3s e o vLLM dentro dele.
- **Demonstração.** O Rafa quer que a demonstração mostre o roteamento entre modelos (MaaS) sem depender só da OpenRouter.

## Decisão (proposta)

1. **Upstreams do LiteLLM** (o gateway do ADR-0006). Os passos continuam vendo só `OPENAI_BASE_URL` e o nome lógico em `MODEL` (D-09).

| Upstream | Onde | Rotas | Classe de dado |
| --- | --- | --- | --- |
| vLLM, imagem pinada por digest, modelo de licença Apache-2.0 | RTX 3060 do desktop, dentro do k3s do desktop (plugin de GPU da NVIDIA) | `simple`, `internal` | D0 a D2 |
| Um provedor hospedado pago por token (a escolher, ver item 4) | Externo | `fix-n2`; juiz do G-P1 | Só D0 |
| OpenRouter | Externo | Reserva das rotas externas, com o mesmo modelo ou um equivalente pinado | Só D0 |

2. **O free tier do NIM sai da cadeia padrão.** Ele continua permitido para experimentos manuais com dado D0, fora de rota e fora de medição oficial.
3. **Ordem e limites no LiteLLM.**
   - Cada rota externa tem o provedor pago como primário e a OpenRouter como reserva, por `fallbacks` do LiteLLM.
   - A rota `internal` nunca cai para um upstream externo: sem o vLLM, ela falha.
   - Teto diário em dólares e disjuntor por rota (D-21). O teto mensal fica com o Rafa (D-23).
   - O uso da reserva conta no MLflow como rodada separada: modelo trocado é outra medição (D-40).
4. **Escolha do provedor pago.** O Rafa escolhe entre os parceiros que hospedam modelos abertos. Para entrar, o provedor precisa cumprir os quatro critérios:
   - ter o modelo da rota `fix-n2` ou um substituto aprovado;
   - aceitar `response_format` com `json_schema` ou `json_object`;
   - publicar termos de retenção que proíbam treino com os prompts;
   - ter preço por token publicado.

   Sem um provedor que cumpra os quatro, a rota `fix-n2` fica com a OpenRouter.
5. **vLLM, não Ollama nem o contêiner NIM, na 3060.** O vLLM é Apache-2.0, fala a API OpenAI e usa o xgrammar para saída estruturada. Ele não depende de chave da NGC nem de licença com limite de uso (D-28). O Ollama segue só para desenvolvimento no notebook, como no ADR-0006. O contêiner NIM self-host fica de fora: a licença gratuita não cobre uma demonstração para a empresa.

## Consequências

- O desktop roda o k3s e o vLLM dentro dele (opção B, decisão do Rafa em 2026-12-16). Não há segundo nó de modelo: o upstream vLLM fica no mesmo cluster do gateway. Os manifestos do vLLM no `lab-infra` precisam do plugin de GPU no k3s.
- O G-P1 continua sendo medido no notebook (`qwen3:4b`, ADR-0004). O retry e o juiz passam para o provedor pago, com o modelo pinado e a data registrada.
- O custo deixa de ser zero. O teto diário no LiteLLM é o que segura o D-23.
- A triagem no cluster (`alert-triage`) só muda quando o pin do `triage-eval` subir (ADR-0013): até lá ela usa `json_object` por padrão.
- Na proposta à empresa, os upstreams externos são trocáveis pelo endpoint sancionado (Q-03).
- Os manifestos de LiteLLM e vLLM no `lab-infra` só entram depois do aceite deste ADR.

## Não verificado em 2026-12-10

- Preço, modelos disponíveis, suporte a `json_schema` e termos de retenção de cada parceiro. Esta proposta não traz preços: precisam ser conferidos na página de cada provedor na data da escolha.
- Se o vLLM com um modelo de 4 a 8 bilhões de parâmetros cabe nos 12 GB da 3060 com o contexto da triagem, e qual versão pinar.
- Se o LiteLLM repassa `response_format` com `json_schema` sem alterar o schema para cada upstream.
