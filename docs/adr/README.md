# Decisões de arquitetura (ADRs)

O [Plano Mestre](../PLANO_MESTRE.md) guarda as decisões D-01 a D-44. Toda decisão tomada depois dele entra aqui, um arquivo por decisão, e o Rafa a espelha no doc vivo do plano quando for o caso.

Convenção: `NNNN-titulo-curto.md`, numeração sequencial, com as seções Estado, Contexto, Decisão e Consequências. Uma decisão substituída não é apagada: muda o Estado para "substituída por ADR-NNNN".

| ADR | Decisão | Estado |
| --- | --- | --- |
| [0001](0001-convencao-yaml-grpc.md) | Convenção antes de configuração; YAML; gRPC entre serviços próprios | aceita |
| [0002](0002-base-do-demo-service.md) | Base do demo-service e regras da medição de P5 | aceita; critério de medição substituído pelo ADR-0005 |
| [0003](0003-repositorio-central-pagina-e-memoria.md) | Repositório central, página do projeto e memória em grafo | aceita em parte |
| [0004](0004-modelo-padrao-do-laboratorio.md) | Modelo padrão do laboratório: `qwen3:4b` | aceita |
| [0005](0005-correcao-total-e-regra-de-ouro.md) | Correção 100% na última versão; fix sempre no parent ou na lib | aceita |
| [0006](0006-modelos-por-rota-no-gateway.md) | Modelos por rota no gateway; roteador por A/B em P4 (Decision-1.1 ou Switchyard) | aceita, reduzida pelo ADR-0009 |
| [0007](0007-n2-dentro-do-pod-do-fix.md) | N2 roda dentro do pod do fix, harness do agent-step-images como base da imagem | aceita |
| [0008](0008-executor-argo-sem-ci-nativo-e-avaliador-por-saida.md) | Executor próprio sobre o Argo, P6 descartada; avaliador definido pela saída | aceita |
| [0009](0009-fechamento-da-poc-escopo-e-definicoes.md) | Fechamento da PoC: escopo, corte e definições de P0, P1, P3 e P5 | aceita |
| [0010](0010-codegraph-para-navegacao-de-codigo.md) | CodeGraph para navegação de código nas sessões (adendo ao desenvolvimento) | aceita |
| [0011](0011-classe-de-dado-de-identificadores-de-codigo.md) | Identificadores de código são D0; anonimizar só dado pessoal ou de cliente | aceita |
| [0012](0012-ub-mode-crap-duplicacao-e-mutacao.md) | Critérios do ub-mode: CRAP abaixo de 10, sem duplicação a 0,8, sem mutante sobrevivente | aceita; forma de aplicar a confirmar |
| [0013](0013-alert-triage-template-e-evidencia.md) | `alert-triage`: evento normalizado no MinIO, código do replay em produção, coletor falso | aceita |
| [0014](0014-minio-construido-do-codigo-fonte.md) | MinIO e mc numa imagem própria construída do código-fonte (a MinIO parou de publicar imagens) | proposta |
| [0015](0015-upstreams-do-gateway-vllm-local-e-hospedado-pago.md) | Upstreams do gateway: vLLM na RTX 3060, um provedor hospedado pago e a OpenRouter de reserva; free tier do NIM fora da cadeia | proposta |
