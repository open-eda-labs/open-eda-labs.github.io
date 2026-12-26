# ADR-0020: `demo-service` em Spring Boot 2.7.18

## Estado

Aceita pelo Rafa (item 1 das decisões no PROGRESS, junto com o ADR-0019, o ADR-0020 e o ADR-0022).

Proposta de 2026-12-13 (Claude), a partir do pedido do Rafa de usar a convenção do Spring. Emenda o ADR-0002.

O repositório passou a se chamar `pay-query-ms` em 2026-12-14. Onde este texto diz `demo-service`, leia `pay-query-ms`.

## Contexto

O serviço é um Jetty 9 montado no código, com um servlet e um `switch` de rotas. Isso contraria o ADR-0017. Ele também precisa continuar vulnerável de propósito, para o vuln fixer ter o que corrigir.

## Decisão

- **Base:** Spring Boot 2.7.18, última versão aberta da linha 2.x, com `spring-boot-starter-jetty` para manter o Jetty 9.
- **`demo-parent`** herda do `spring-boot-starter-parent` e continua dono das versões.
- **`demo-lib`** vira biblioteca com autoconfiguração própria.
- **Alvo do fixer:** Spring Boot 4.x.

## Por que é um bom alvo

- A consulta ao OSV em 2026-12-13 achou avisos no 2.7.18 cuja correção aberta só existe no 3.x ou depois, entre eles CVE-2025-22235, CVE-2024-38816 e CVE-2025-41249.
- Subir exige mudar código: `javax` para `jakarta`, registro de autoconfiguração, segurança, Jackson 3 e starters modulares.

## Consequências

- A medição atual do fixer (16 de 26 pacotes) e o primeiro teste dos modelos viram histórico. A base precisa ser medida de novo.
- As versões hoje fixadas no `demo-parent` precisam ser reconciliadas com as do Spring Boot. As que existem como alvo de teste ficam.
- As rotas e os testes atuais precisam continuar verdes na troca.
- Correção paga existe para o 2.7; um scanner pode apontá-la. O alvo é sempre a versão aberta.
