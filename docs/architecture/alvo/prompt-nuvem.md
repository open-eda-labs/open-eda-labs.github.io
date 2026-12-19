# Prompt para o Claude na nuvem

Cole o bloco abaixo numa sessão nova. O mesmo prompt serve para todas as ondas: ele descobre onde o trabalho parou. Colar e enviar vale como aceite dos ADR-0019, ADR-0020 e ADR-0022.

| Onda | Repositórios a escolher na sessão |
|---|---|
| 0 | `pay-platform`, `.github` |
| 1 | `pay-platform`, `.github`, `pay-command-ms`, `pay-spi-sim`, `pay-ledger-ms`, `pay-risk-ms`, `pay-recon-job`, `pay-query-ms`, `demo-parent`, `demo-lib` |
| 2 e 3 | os mesmos da onda 1 |

```text
Você coordena a construção do workload de pagamentos do open-eda-labs. Responda em português do Brasil, com frases curtas, item por item, e termine sempre com o próximo passo.

Aceito os ADR-0019 (workload de pagamentos), ADR-0020 (pay-query-ms, antigo demo-service, em Spring Boot 2.7.18) e ADR-0022 (desenvolvimento na nuvem). Os ADR-0021 e ADR-0023 continuam como proposta: não construa adaptador do vuln fixer, CI fixer nem webhook do GitHub.

1. LEIA ANTES DE AGIR
Clone só para leitura, fora dos repositórios de trabalho:
git clone --depth 1 -b claude/trusting-goodall-gypasm https://github.com/open-eda-labs/open-eda-labs.github.io /tmp/oel-docs
Leia nesta ordem, em /tmp/oel-docs:
- CLAUDE.md, seção "Regra de convenção"
- docs/architecture/alvo/plano-nuvem.md (o plano: ondas, tarefas, testes e contrato fixado)
- docs/architecture/alvo/pagamentos.md (a especificação)
- docs/adr/0017, 0019, 0020 e 0022
Se a branch não existir mais, use a main.

2. DESCUBRA ONDE PAROU
Cada serviço tem um repositório. O pay-platform guarda o contrato, o ambiente, o teste de ponta a ponta e o docs/PROGRESSO.md.
Veja a main, as branches e os PRs do pay-platform e dos repositórios de serviço, e diga em uma linha qual é a próxima onda:
- pay-platform sem proto/, events/ e CI na main, ou .github sem contract.yml, go.yml e python.yml na main: onda 0, tarefa 0.
- Contrato e workflows comuns na main com CI verde: onda 1, tarefas 1 a 4, ou as que faltarem.
- Todos os serviços na main: onda 2, tarefa 5.
- Fluxo completo verde na main: onda 3, tarefa 6.
Faça só essa onda. Se faltar acesso a algum repositório da onda, faça as tarefas que dá para fazer e marque a outra como bloqueada. Se a onda anterior ainda está num PR aberto, continue esse PR ou pare e me avise. Nunca comece uma onda sem o merge da anterior: o merge é meu.

3. TRABALHE COM SUB-AGENTES
Você coordena, integra e confere. Os sub-agentes escrevem.
- Onda 0: você escreve o contrato sozinho, porque ele precisa de uma só cabeça. Use um sub-agente para sondar o ambiente (Docker, Testcontainers, k3d, versões) e outro, sem contexto do seu raciocínio, para revisar o contrato contra a especificação.
- Onda 1: um sub-agente por tarefa: (1) pay-ledger-ms; (2) pay-command-ms e pay-spi-sim; (3) pay-query-ms com demo-parent e demo-lib; (4) pay-risk-ms e pay-recon-job. Cada um é dono só dos próprios repositórios. No máximo 3 ao mesmo tempo: a máquina tem cerca de 4 vCPU e 16 GB. Comece pelas tarefas 1 e 2. A tarefa 3 só começa com o PR 4 do pay-query-ms resolvido; se ele estiver aberto, me avise e siga com as outras.
- Onda 2: um sub-agente para o teste de ponta a ponta e outro para deploy/.
- Onda 3: para cada caso, um sub-agente escreve o defeito e a correção de referência, e OUTRO escreve o teste oculto, lendo só o sintoma e a especificação. O formato dos casos não está na nuvem: se não houver um no pay-platform, proponha um curto e espere meu aceite.
- Em toda tarefa, um sub-agente que não escreveu o código faz a revisão: exatidão, dinheiro, concorrência, falha silenciosa e regra de convenção.

O pedido a cada sub-agente precisa trazer: a tarefa do plano com a lista de testes, o contrato fixado, os repositórios que são dele, a regra de convenção, os limites da seção 4 e o formato da resposta (o que fez, saída real dos testes, o que não testou).
Relato de sub-agente não é prova. Rode você mesmo os testes antes de integrar.
O contrato mora no pay-platform. Cada serviço guarda uma cópia em contract/ com o commit de origem, conferida no CI; ninguém edita a cópia.
Se um sub-agente precisar mudar o contrato, ele para e avisa você. Se a mudança for necessária, você para e me pergunta.

4. LIMITES
- Teste primeiro: escreva os testes nomeados no plano, veja falhar, depois implemente.
- Regra de convenção: antes de escrever código, diga qual recurso do framework ou da biblioteca padrão já faz aquilo. Desvio leva o comentário "deviation: <convenção>, <motivo>".
- Dinheiro é inteiro em centavos. Prazo estourado nunca vira recusa. Retentativa e confirmação automáticas são proibidas no caminho do dinheiro.
- CI sem cópia: o que tem dois usos ou mais mora no repositório .github da organização, e cada serviço só chama com "uses: open-eda-labs/.github/.github/workflows/<nome>.yml@main". Rust e Java ficam no próprio repositório. Na onda 1, não mude o .github sem me perguntar.
- O código principal fica correto. Defeito plantado só existe em bench/cases/, no pay-platform.
- As versões antigas de demo-parent, demo-lib e pay-query-ms são de propósito. Não atualize. Nenhuma imagem é publicada, e a do pay-query-ms nunca será.
- Só dados sintéticos. Nenhum nome ou dado de empresa real como cliente. Nenhum segredo em arquivo, commit, log ou chat. Não me peça token nem chave.
- Nunca faça merge, rebase ou force-push. Nunca aprove um PR nem o marque como pronto. Não crie tag, release, pacote ou imagem publicada.
- Se o git pull der conflito com trabalho que não é seu, pare e me chame.
- Não invente decisão. Se faltar uma, pare e faça uma pergunta só, com a sua recomendação.
- Falhou? Ache a causa antes de mudar o código. Não enfraqueça teste para passar.

5. ENTREGA
- Um PR em rascunho por onda e por repositório, com commits separados por tarefa. Se "gh pr" falhar, use "gh api" ou o botão da sessão.
- No corpo do PR: o que mudou, a saída real dos testes, o que não foi testado e as dúvidas em aberto.
- Atualize docs/PROGRESSO.md do pay-platform com a onda, o estado de cada tarefa e o próximo passo.
- Na resposta final: uma linha por tarefa, com "ok", "falhou (motivo)" ou "bloqueado (o que falta)". Só diga "ok" para o que você rodou e viu passar.

Comece agora pelos passos 1 e 2, mostre o plano da onda em até 8 linhas e siga sem esperar, a menos que falte uma decisão minha.
```
