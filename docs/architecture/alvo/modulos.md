# Módulos do laboratório

**Estado:** proposta de 2026-12-13, à espera do aceite do Rafa. Nada foi movido no cluster.

**Objetivo:** alta coesão e baixo acoplamento. Cada módulo entra, sai ou muda de máquina sem alterar os outros. É a D-01 aplicada à infraestrutura: cobrar o contrato entre as peças, não o produto.

## Módulos e contratos

| Módulo | Peças | Recebe | Entrega |
|---|---|---|---|
| `workload` | k6, `pay-command-ms`, `pay-ledger-ms`, `pay-risk-ms`, `pay-recon-job`, `pay-spi-sim`, `pay-query-ms`, NATS, PostgreSQL | carga HTTP | OTLP |
| `observability` | OTel Collector, Prometheus, Loki, Jaeger, Grafana | OTLP | PromQL, LogQL e webhook de alerta |
| `intake` | intake-adapter, MinIO | webhook do Grafana e do GitHub | CloudEvents no S3 e submissão do workflow |
| `agents` | Argo Workflows, triagem, vuln fixer, CI fixer | parâmetros do `WorkflowTemplate` | saída no `triage-contract` |
| `gateway` | LiteLLM (com o Switchyard como plugin), MLflow | API no formato OpenAI, com nome lógico de modelo | resposta do modelo, traces para o MLflow e métricas por modelo para o Prometheus |
| `inference` | vLLM | API no formato OpenAI | resposta do modelo e métricas para o Prometheus |

## Regras

1. Um namespace e uma pasta por módulo, cada um aplicável sozinho.
2. Um módulo só conhece o endereço e o contrato do outro. Os endereços ficam num único lugar por ambiente.
3. NetworkPolicy por módulo: só o contrato atravessa.
4. Cada módulo tem os próprios Secrets e volumes.
5. A máquina onde o módulo roda é escolha do ambiente, não do módulo.

## Roteamento de modelos

**Decisão do Rafa (2026-12-13, revista no mesmo dia):** quem roteia é o LiteLLM. O `pplx-decider` saiu do desenho.

- **Modelos hospedados:** rota fixa por tipo de tarefa, com reserva. Modelo novo é uma entrada na configuração do LiteLLM.
- **Modelos locais:** o Switchyard, plugin do LiteLLM, continua planejado.
- **Por que sem roteador hospedado:** cada uso já tem modelo definido, então não há o que decidir. Volta a ser opção quando dois modelos disputarem a mesma tarefa e uma medição mostrar ganho (ADR-0006).

A separação entre dado sensível e não sensível acontece antes, por regra em código e pela classe do dado (D-42). Na dúvida, o dado é tratado como sensível e fica no caminho local. D3 não vai a modelo nenhum.

**A verificar na instalação:**

- O Switchyard só tem o que escolher com dois ou mais modelos locais, e a RTX 3060 tem 12 GB.
- A integração do Switchyard com o LiteLLM é experimental.
- O caminho local do Switchyard usa só algoritmo que não chama modelo hospedado.

## Modelos hospedados no NVIDIA NIM

| Uso | Modelo | Estado |
|---|---|---|
| Engenharia, código | `minimaxai/minimax-m3.1-flash` | principal da rota `fix-n2`, escolhido pelo Rafa em 2026-12-13 (18 de 18 no teste); rota ainda não ligada |
| Engenharia, código | `nvidia/nemotron-3.5-super-vl-120b-a12b` | reserva da rota `fix-n2` (15 de 18 no teste); rota ainda não ligada |
| Decisão, avaliação | `nvidia/nemotron-3.5-super-vl-120b-a12b` | usado como juiz do G-P1 |
| Decisão, avaliação | `nvidia/nemotron-3.5-lightning-30b-a3b` | usado no retry da triagem do G-P1 |

O juiz e o retry chamam o NIM direto hoje. No desenho, eles já aparecem atrás do LiteLLM, que é o alvo.

## Como está hoje

- Quase tudo está no namespace `lab`, aplicado por um único `kustomization.yaml`.
- `workflows/alert-triage.yaml` traz os endereços do MinIO e do Ollama escritos no arquivo.
- Os manifestos do `pay-query-ms`, do `intake-adapter` e do Job `minio-users` também trazem endereços fixos.
- O `make up` sobe tudo ou nada.

## Onde cada módulo roda

**Direção do Rafa (2026-12-13):** laboratório de Kubernetes sem ferramenta exclusiva de nuvem, montado no desktop e acessado pela Tailscale.

| Máquina | Papel |
|---|---|
| `k8s-lab` (desktop com RTX 3060) | k3s com todos os módulos, inclusive `inference` na GPU |
| Notebook | Desenvolvimento, `kubectl` e navegador pela tailnet. O k3s dele fica como segundo cluster, ligado só para testar portabilidade |

**`k8s-lab`:** Ryzen 5 5600X (6 núcleos), 24 GB de RAM, RTX 3060 de 12 GB, CachyOS em modo terminal, em dual boot com Windows.

**Cabe?** Estimativa, a medir no próprio desktop:

| Parte | RAM |
|---|---|
| CachyOS sem interface gráfica | cerca de 1 GB |
| k3s e pods de hoje | cerca de 2,5 GB |
| Peças novas (Loki, Jaeger, Collector, NATS, LiteLLM com Postgres, pay-query-ms) | 2 a 3 GB |
| vLLM, fora da GPU | 4 a 6 GB |
| Pico do vuln fixer (Maven) | 2 a 4 GB |
| **Total** | **12 a 17 GB de 24** |

**Cuidados:**

- Com o Windows ligado, o lab fica fora do ar.
- O CachyOS atualiza kernel e driver a toda hora. Atualizar o sistema só de propósito, nunca no meio de um teste.
- O vLLM passa a rodar dentro do k3s, com o plugin de GPU da NVIDIA. A ADR-0015 previa a RTX 3060 fora do k3s e precisa de ajuste.

**Clusters separados, não nós remotos de um cluster só.** Com contrato por rede, cada lado sobrevive à queda do outro. Um nó remoto do mesmo k3s dividiria o controle e a rede interna, e a integração do k3s com a Tailscale é experimental.

**Para não criar dependência:** só Kubernetes padrão nos módulos. A Tailscale liga as máquinas, mas nenhum manifesto depende dela: trocar a rede muda só endereços.

## Prova de que é plug-n-play

| # | Teste | Passa se |
|---|---|---|
| 1 | Subir cada módulo sozinho num cluster vazio | Fica pronto sem os outros |
| 2 | Desligar `observability` | Os pods de `intake`, `agents` e `gateway` seguem prontos |
| 3 | Trocar o Ollama pelo vLLM | Muda só o endereço no ambiente |
| 4 | Rodar `observability` no desktop, com o resto no notebook | O alerta dispara o workflow, mudando só endereços |

## Nuvem

Fora do plano. Uma VM Linux comum de qualquer provedor pode receber um módulo pelo mesmo caminho, sem serviço gerenciado. O `workload` nunca sai do laboratório: o `pay-query-ms` é vulnerável de propósito, e a imagem não pode ser publicada.

## Ordem

1. Separar em namespaces e pastas, sem trocar nenhuma peça.
2. Centralizar os endereços e rodar os testes 1 e 2 no notebook.
3. Pôr o desktop na tailnet e subir o k3s nele.
4. Levar os módulos para o desktop, um por vez, começando por `observability`, e rodar o teste 4.
5. vLLM na GPU do desktop e o teste 3.
