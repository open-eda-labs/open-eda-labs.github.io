# ADR-0017: Regra de convenção para todo código escrito com IA

## Estado

Princípio pedido pelo Rafa em 2026-12-13 ("sempre priorizar melhores práticas, tal como o Spring convention over configuration"). O texto da regra e a verificação no CI são proposta (Claude). Amplia o ADR-0001, que já decidiu "convenção antes de configuração" para a configuração da org.

## Contexto

Código gerado por IA tende a trazer o que o framework já faz: servidor montado à mão, leitura própria de configuração, valores padrão repetidos, wrappers de um uso só. O `demo-service` atual é exemplo: Jetty montado no código e um `switch` de rotas.

Seguir o padrão às cegas também é perigoso com dinheiro. Valores padrão conferidos na documentação em 2026-12-13: servidor HTTP do Go sem prazo; gRPC sem prazo; Rust em release sem checagem de estouro de inteiro; assinatura com callback no `nats-py` confirma sozinha; JetStream reentrega sem limite; PostgreSQL sem prazo de comando; Spring Boot amostra 10% dos traces.

## Decisão

1. Antes de escrever código ou configuração, diga qual recurso do framework, da biblioteca padrão ou da plataforma já faz isso, e use-o.
2. Não escreva à mão rota, pool, leitura de configuração, migração, verificação de saúde, exportação de telemetria, mapeamento de linha ou manifesto que a ferramenta da stack já entrega.
3. Não repita valor padrão. Cada ajuste explícito leva um motivo de uma linha.
4. Siga a estrutura de pastas, os nomes e os plugins padrão da stack.
5. Nada de wrapper, classe base ou opção sem um segundo uso real.
6. **Exceção, sempre explícita:** prazo, retentativa, confirmação de mensagem, tamanho de pool, limite de transação, chave de idempotência, arredondamento, estouro de inteiro, autenticação, TLS e amostragem de trace.
7. Retentativa e confirmação automáticas são proibidas em caminho que move dinheiro.
8. Desvio só por segurança, dinheiro ou medição. Deixe o comentário `deviation: <convenção>, <motivo ou medida>`.
9. Na revisão, pergunte de cada linha de configuração e de cada classe de infraestrutura: "o que quebra se eu apagar?". Se a resposta for "nada", apague.
10. Versão antiga no `demo-parent`, na `demo-lib` e no `pay-query-ms` (antigo `demo-service`) é intencional. Não atualize sem pedido.

A regra vai no `CLAUDE.md` de cada repositório, porque a sessão na nuvem só lê o que está no repositório.

**Verificação por ferramenta, não por texto (proposta).** Entra junto com o código de cada stack:

| Stack | Verificação |
| --- | --- |
| Contratos | `buf lint` e `buf breaking` |
| Go | `sqlc diff`, `go vet`, regra para `http.Server` sem prazo |
| Rust | `cargo sqlx prepare --check`; `clippy` negando `float_arithmetic` e `arithmetic_side_effects` no `ledger` |
| Java | Maven Enforcer |
| Python | `ruff` padrão, `uv lock --check` |
| Manifestos | `kustomize build` com `kubeconform` |

## Consequências

- Menos código para revisar e manter. O item 9 dá a quem revisa um critério mecânico.
- A lista do item 6 precisa ser conferida em todo PR: é onde o padrão perde dinheiro.
- "Esse padrão é seguro para dinheiro?" e "essa abstração é necessária?" continuam sendo julgamento humano.
