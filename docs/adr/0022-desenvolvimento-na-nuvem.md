# ADR-0022: Desenvolvimento pelo Claude na nuvem

## Estado

Proposta de 2026-12-13 (Claude), a pedido do Rafa.

## Contexto

Compilar cinco serviços e rodar o laboratório na mesma máquina disputa memória: a última medição do ultrabook deu 20,4 GB, com teto de 21 GB.

## Decisão

- **Nuvem:** código, testes com contêiner e PR em rascunho.
- **GitHub Actions:** teste de ponta a ponta, contrato e lint.
- **Ultrabook:** k3s, chamadas ao NIM e imagem do `demo-service`, que nunca é publicada.
- **Contrato primeiro:** nenhuma sessão paralela começa antes do merge do contrato.
- **Uma sessão por onda**, com um sub-agente por conjunto de pastas e no máximo três ao mesmo tempo.
- **Repositório novo:** `payments-lab`, um só para os serviços, o contrato e a bancada. O Java fica nos três repositórios atuais.

## Consequências

- Nenhum segredo vai para a nuvem.
- O que não está no GitHub não existe para a sessão: os documentos precisam de push antes.
- Testcontainers e k3d na nuvem não são documentados. A primeira tarefa testa os dois.
- As sessões usam a mesma cota do plano que o uso local.

Detalhes em [plano-nuvem.md](../architecture/alvo/plano-nuvem.md).
