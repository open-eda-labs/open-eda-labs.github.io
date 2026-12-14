# ADR-0023: Agente que corrige falha de CI, acionado por webhook do GitHub

## Estado

Proposta de 2026-12-13 (Claude), a pedido do Rafa. Se aceita, muda a premissa da D-41 (laboratório sem endereço público) e acrescenta uma fonte ao intake (D-36).

## Contexto

O CI dos serviços roda no GitHub Actions (D-28). Falha de CI tem gatilho, entrada e prova próprios, então não cabe nos dois agentes atuais. O ADR-0021 recusa agente por tecnologia, não agente por gatilho.

## Decisão

- **Agente novo, `ci-fix`**, como `WorkflowTemplate` do Argo: `collect`, `reproduce`, `fix`, `publish` e `notify`.
- **Gatilho:** evento `workflow_run` com `conclusion: failure`, enviado pela mesma GitHub App que abre o PR.
- **Entrada pelo `intake-adapter`**, numa porta separada que só responde a `POST /v1/github`, exposta por Tailscale Funnel.
- **Sem reprodução, sem correção:** se a falha não se repete no k3s, o agente avisa e para.
- **Pacotes por tecnologia:** usam o mesmo comando de prova dos adaptadores do vuln fixer.
- **Travas em código:** não mexe em CI, imagem, script nem enfraquece teste; ignora fork e as próprias branches; uma tentativa por commit; PR sempre em rascunho.

## Alternativas

- Webhook direto no Argo Server: ele suporta, mas ficaria exposto na internet.
- Consulta periódica à API: dispensa endereço público. Fica como plano B.
- `gh webhook forward`: só para teste, segundo o GitHub.

## Consequências

- Primeira porta pública do laboratório. A assinatura HMAC, a lista de repositórios e o botão de desligar passam a ser a defesa.
- O GitHub não reenvia entrega que falhou: com o laboratório desligado, o reenvio é manual, em até 3 dias.
- O token da App dura uma hora. Falta um gerador de token por execução, o que também vale para o vuln fixer.
- O pod do agente não tem Docker: os testes precisam aceitar banco e NATS por variável de ambiente.

Detalhes em [ci-fixer.md](../architecture/alvo/ci-fixer.md).
