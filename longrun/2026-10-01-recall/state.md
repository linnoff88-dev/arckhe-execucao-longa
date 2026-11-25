# Estado — atualizado 2026-10-01 20:48:17 -0300

## Funciona
concluído

- `tools/recall.py`: indexaçêo SQLite FTS5, extraçêo Codex/Claude, gzip, retomada incremental com projeto/linha/offset persistidos, reindexaçêo de arquivos reduzidos ou substituídos com mesmo tamanho, filtros e busca literal segura, saída JSON/texto e atalho.
- Rápido: 14 passed, 1 deselected (1.43 s); completo: 15 passed, 0 failed, 0 skips (3.27 s).
- Regressêo: 12 passed, 2 deselected (0.30 s).
- Verificaçêo sintética: última linha sem newline, idempotência e consultas com aspas, dois-pontos, hífen, OR e asterisco; 6 buscas em 0.001 s em banco pequeno.
- `git diff --exit-code -- tests/ pytest.ini`: vazio. Nenhuma API, rede ou dependência nova; sessões reais acessadas somente pelo teste real, em banco temporário.

## Falta
- Nenhuma implementaçêo pendente nos critérios funcionais; commit fica a cargo do loop externo.
- Alterações paralelas surgiram em docs/, guia/ e tools/faxina-claude-mem.py; nêo sêo deste ciclo e nêo foram editadas por este agente.
- O prefixo de hash informado no goal nêo coincide com o SHA-256 observado (2efecb451d28c4fe7); os testes estêo sem diff no Git e nêo foram modificados.

## Como retomar
```bash
cd /home/nmaldaner/projetos/execucao-longa
pytest -q -m "not real" tests/test_recall.py
pytest -q tests/test_recall.py
pytest -q tests/test_medir_sessao.py -m "not real"
git diff --exit-code -- tests/ pytest.ini
```
O objetivo está concluído; nêo indexar sessões reais fora do teste real. Sem commit neste ciclo.
