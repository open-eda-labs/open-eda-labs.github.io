# ADR-0010: CodeGraph para navegação de código nas sessões de desenvolvimento

## Estado

Aceita em 2026-12-06 (Rafa), como adendo ao desenvolvimento. Ferramenta de quem desenvolve, não peça do laboratório: não muda o Plano Mestre nem as fases.

## Contexto

As sessões trabalham com oito repositórios clonados lado a lado. O grafo do Graphify (ADR-0003) é a memória entre máquinas e cobre documentos e código, mas é regenerado só ao fim das tarefas. Para achar símbolos, chamadores e caminhos de chamada durante o trabalho, a sessão lia arquivos inteiros ou usava grep.

## Decisão

1. **CodeGraph** (`@colbymchenry/codegraph`, MIT, local, sem modelo) entra como ferramenta de navegação de código em toda sessão de desenvolvimento, pelo MCP e pela linha de comando (`codegraph explore`, `codegraph query`, `codegraph node`).
2. **Versão pinada: 1.6.4** (de 20/11/2026). A 1.6.5 a 1.6.7 tinham menos de duas semanas em 06/12/2026. Atualizar com `npm install -g @colbymchenry/codegraph@<versão>` e reindexar com `codegraph index`.
3. **Telemetria desligada** (`codegraph telemetry off` e `DO_NOT_TRACK=1`). Nenhum código sai da máquina.
4. **O índice fica fora do Git.** Cada repositório tem `.codegraph/` no `.git/info/exclude` da máquina. O índice é local e se reconstrói com `codegraph init` em segundos. Nenhum arquivo de configuração por repositório (ADR-0001).
5. **Papéis.** O CodeGraph responde "onde está e quem chama" durante a tarefa. O Graphify continua sendo a memória entre máquinas e entra no PR do repositório central (ADR-0003). Um não substitui o outro.

## Consequências

- O container da sessão cloud é efêmero: a instalação e os índices somem com ele. O script de setup do ambiente instala a versão pinada e indexa os repositórios presentes. Sem o script, a sessão roda os passos de `## Como instalar` abaixo.
- `codegraph install` grava a configuração do MCP, um gancho de prompt e uma permissão no `~/.claude` da máquina. Fica fora dos repositórios.
- Arquivos que não são código (YAML do Argo, manifestos Kubernetes, Markdown) não entram no CodeGraph; para eles valem o Graphify e a leitura direta.

## Como instalar

```bash
npm install -g @colbymchenry/codegraph@1.6.4
codegraph telemetry off
codegraph install --target claude --location global --yes
for r in */; do (cd "$r" && [ -d .git ] && codegraph init . && (grep -qx '.codegraph/' .git/info/exclude || echo '.codegraph/' >> .git/info/exclude)); done
```

O último comando roda na pasta que contém os repositórios clonados.
