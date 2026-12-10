# ADR-0012: Critérios do ub-mode para o código da org: CRAP, duplicação e mutação

## Estado

Aceita em 2026-12-08 (Rafa) para a adoção dos critérios e das ferramentas. A forma de aplicar (itens 4 e 5) é proposta do Claude, a confirmar.

## Contexto

Os portões de qualidade da org são lint, tipos e testes verdes. Nada mede se os testes pegam defeitos, se a função é complexa demais para a cobertura que tem ou se há código duplicado. O [ub-mode](https://github.com/unclebob/ub-mode) junta três ferramentas para isso, todas locais, sem modelo, licença 0BSD e com suporte a Python, Go e Java (as linguagens da org):

- [crapper](https://github.com/unclebob/crapper): CRAP por função, `CC² × (1 − cobertura)³ + CC`.
- [dryer](https://github.com/unclebob/dryer): duplicação estrutural por similaridade de Jaccard.
- [mutator](https://github.com/unclebob/mutator): testes de mutação; um mutante que sobrevive é um teste que falta.

## Decisão

1. **Critérios do ub-mode.** Toda função com CRAP abaixo de 10. Nenhum par de blocos com similaridade de 0,8 ou mais. Nenhum mutante sobrevivente em código coberto: mata-se com teste, ou o código morto sai.
2. **Versões pinadas** (D-40). As ferramentas não publicam release; pina-se o commit: crapper `fdd0c01`, dryer `ad371d4`, mutator `264dc96` (de 25 e 26/11/2026). `tree-sitter-language-pack==1.29.0` nos três ambientes: a 2.0.0 removeu `download` e quebra as três.
3. **Fora do Git.** `.metrics/`, `target/coverage/`, `target/mutation-workers/` e `.coverage` ficam no `.git/info/exclude` da máquina, como o `.codegraph/` (ADR-0010). Nenhum arquivo de configuração por repositório (ADR-0001).
4. **Catraca, não big bang** (proposta). Função nova ou alterada cumpre o item 1 no mesmo PR (`--changed`). A dívida medida abaixo é paga quando a função for tocada, não num PR de limpeza.
5. **CI depois** (proposta). Primeiro como prática da sessão e item de revisão. Um passo no workflow reutilizável do `.github` só entra quando a dívida de um repositório zerar; antes disso o portão ficaria vermelho sem ninguém ter piorado nada.

## Medição de 2026-12-08

`triage-eval` (Python, 265 testes, cobertura de linhas 97%):

- crapper: 12 funções com CRAP 10 ou mais. A pior é `report.compute` (CC 52, CRAP 52,1); depois `audit.sample` 17, `run._assemble` 16,1, `report._row` 16, `audit.score` 15,3, `judge.judge_run` 15. A cobertura é alta: o problema é complexidade, e a saída é dividir a função.
- dryer: nenhuma duplicação a 0,8.
- mutator: 321 mutantes; 236 mortos, 60 sobreviventes e 25 em linhas sem cobertura (escore 80%). Sobreviventes por arquivo: `run.py` 13, `report.py` 12, `cli.py` 10, `judge.py` 9, `audit.py` 7, `llm.py` 6, `context.py` 2, `canary.py` 1. No `report.py`, vários estão em comparações de limiar (`>` trocado por `>=`, `==` por `!=`): os testes não fixam a borda dos limiares do G-P1.

`intake-adapter` (Go):

- crapper: 6 funções com CRAP 10 ou mais. `cmd/intake-adapter.run` (90, sem teste) e `cmd/burst.main` (30, sem teste) são os `main`; `burstgen.Run` 23,4, `normalize.FromGrafana` 21, `server.grafana` 19, `verify.Check` 10.
- dryer: um par com similaridade 1,0, `FailNext` de dois fakes de teste com 4 linhas (`dispatch/fake.go` e `payload/payload.go`). Aceito: juntar os dois criaria um pacote só para isso.
- mutator: 278 mutantes; 173 mortos, 69 sobreviventes e 28 sem cobertura (escore 71%). `burstgen` (gerador de rajada) tem 41 dos 69; `normalize` 10, `audit` 7. O pacote `contract` não foi mutado: o mutator monta um overlay por symlink, e o `go:embed` recusa arquivo que não é regular.

`demo-*` (Java): não medidos (são demos para o vuln fixer).

### Medição de 2026-12-10

`agent-workflows` (passos Python, 220 testes). O crapper procura `unittest`; aqui vai com `--coverage-command` rodando o pytest sob o coverage. Cada arquivo foi mutado com os testes que o cobrem (`--test-command`, pytest com `-x`), porque a suíte inteira leva cerca de 60 s:

- crapper: 0 funções com CRAP 10 ou mais (maior 9,0: `fix.main` e `publish.service_line`), cobertura de 100% em quase todas.
- dryer: nenhuma duplicação a 0,8.
- mutator: 313 mutantes, 313 mortos, 0 sobreviventes, 0 sem cobertura (`fix.py` 146, `publish.py` 73, `scan.py` 37, triagem 31, `common.py` 18, `notify.py` 8). Nenhuma mudança de código foi preciso.

`intake-adapter`, junto com o `golangci-lint` v2.15.0 (commit `b7bd125`): o mutante `make(chan error, 0)` em `serve` sobrevivia, porque o `TestServeLeavesNoGoroutine` procurava `main.serve.func1` e a pilha mostra o caminho do pacote. Com o nome corrigido, o teste derruba o mutante: 106 de 106 mortos nos arquivos alterados.

`triage-eval` (commits `f0df48d` e `b52b88f`): 299 mortos e 0 sobreviventes no repositório inteiro antes da troca para o schema de geração sem `pattern`; depois dela, 7 de 7 no `context.py`. CRAP máximo 9,3.

`triage-eval`, registro das retomadas no `meta.json` (`5072204`): 34 de 34 mortos no trecho novo, depois de reforçar o teste (sobreviviam `[-1]` trocado por `[0]` e `sort_keys` desligado).

`agent-step-images` (`n2-adapter`, `63a17a5`), medido pela primeira vez. O mutator só lê arquivo `.py` e roda cada mutante num overlay de symlinks, e o teste carrega o adaptador pelo caminho com `Path(__file__).resolve()`, que volta ao original: os 57 mutantes "sobreviviam" sem o teste ver a mutação. Medição feita numa cópia: adaptador renomeado para `n2_adapter.py` com symlink no nome antigo, teste importando o módulo pelo nome e sem `resolve()`, e `PYTHONDONTWRITEBYTECODE=1` (o `.pyc` do script sem extensão ficava velho). Resultado: 39 de 57 mortos; com testes novos (mensagens de log, `follow()` direto, `check()` do lado do que passa, `inputs()` com uma condição faltando por vez) e o `flush=True` do log fora (equivalente), 56 de 56.

### Dívida paga (2026-12-08)

`intake-adapter`, commits `26070a1` e `26577fd`, revisados: 0 funções com CRAP 10 ou mais (maior 9,0), 262 de 262 mutantes mortos, só o par `FailNext` no dryer. Os dois `main` viraram funções testáveis. Mudança observável: um SIGTERM durante a subida agora encerra de forma limpa (saída 0) em vez de matar o processo (143).

`triage-eval`:

Commits `0272e8a`, `8776061` e `fece18b`: 0 funções com CRAP 10 ou mais (maior 9,3), sem duplicação, 0 mutantes sobreviventes (288 mortos), 323 testes. Os 7 mutantes ainda listados como sem cobertura ficam em linhas de continuação de `def` com várias linhas, que o coverage.py não registra; aplicados à mão, todos derrubam a suíte. Onde o mutante era equivalente, o código saiu em vez de ganhar teste. Uma dessas remoções mudava o comportamento (CSV de rótulos ordenado com o cabeçalho junto) e foi corrigida: o CSV agora tem de começar pelo cabeçalho.

## Consequências

- O mutator roda a suíte uma vez por mutante. No `triage-eval`, 321 mutantes levam dezenas de minutos com 4 workers. Para o dia a dia, `--changed` ou `--since-last-run`.
- Os critérios medem a qualidade dos testes, não desempenho. Teste de desempenho segue fora deste ADR; o `intake-adapter` já tem benchmarks.
- Atualizar uma ferramenta é trocar o commit pinado aqui, depois de duas semanas da publicação.

## Como instalar

```bash
mkdir -p ~/ub && cd ~/ub
for r in crapper:fdd0c01 dryer:ad371d4 mutator:264dc96; do
  git clone -q "https://github.com/unclebob/${r%%:*}.git" && git -C "${r%%:*}" checkout -q "${r##*:}"
  "./${r%%:*}/${r%%:*}" --help >/dev/null
  "${r%%:*}/.venv/bin/pip" install -q 'tree-sitter-language-pack==1.29.0'
done
```

O mutator procura o crapper em `../crapper`; por isso os três ficam lado a lado. Uso, na raiz do repositório medido: `~/ub/crapper/crapper`, `~/ub/dryer/dryer --threshold 0.8 src tests`, `~/ub/mutator/mutator --changed`.
