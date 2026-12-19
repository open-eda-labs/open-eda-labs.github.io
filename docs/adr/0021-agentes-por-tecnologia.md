# ADR-0021: Triagem e fixer por tecnologia, sem agente novo

## Estado

Proposta de 2026-12-13 (Claude), a pedido do Rafa. Se aceita, muda a D-29 (fixer só em Maven) e o nível N3 do contrato.

## Contexto

A triagem tem consultas fixas por regra, com textos de JVM, e o modelo não recebe o runbook. O fixer e o contrato só conhecem Maven. O workload novo tem Go, Rust, Python, Java, PostgreSQL e NATS.

## Decisão

- **Nenhum agente novo por tecnologia.** (O CI fixer, do ADR-0023, tem outro gatilho.) Incidente atravessa camadas; um agente por tecnologia veria só a própria.
- **Triagem:** pacotes em YAML por tecnologia, com consultas, causas e ações aceitas. O código escolhe os pacotes pelos atributos do OpenTelemetry.
- **Fixer:** um adaptador por ecossistema para ler, subir e provar. O resto do passo `fix` não muda.
- **Gatilho do fixer configurável:** cron local (padrão), alerta do Dependabot ou os dois. O Dependabot só dá a partida; a detecção continua no OSV-Scanner. Detalha a D-30, que já previa essa fonte extra pelo `intake-adapter`, e depende da porta do ADR-0023.
- **Tipo novo:** correção de código próprio, que só começa depois de aprovação humana da triagem.
- **Alerta de dinheiro sai sempre como `escalate`**, imposto por código.

## Consequências

- O contrato muda: ecossistemas Go, crates.io e PyPI, nomes de pacote sem `grupo:artefato` e avisos `RUSTSEC` e `GO`.
- O OSV-Scanner 2.7.1 já detecta nos três formatos (testado com `go.mod`, `Cargo.lock` e `uv.lock`). A correção automática dele só cobre npm e Maven.
- O replay v1 não serve para medir o runbook no prompt: o gabarito saiu dos mesmos runbooks. É preciso o v2.
- Varredura não encontra falha de regra de negócio. Essa detecção continua com teste e revisão.

Detalhes em [agentes.md](../architecture/alvo/agentes.md).
