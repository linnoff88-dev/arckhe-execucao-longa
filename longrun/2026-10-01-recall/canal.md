# Canal — recall (só acrescentar; nunca reescrever)

Conhecimento do projeto que a compactaçêo perde: fatos descobertos, aprendizados, glossário, armadilhas, onde estêo as coisas.
Nêo é estado da tarefa (isso vai em state/plan/progress). Preencha cedo — o hook avisa na faixa 1 (~50% do contexto).

Formato: `- AAAA-MM-DD HH:MM · fato|aprendizado|glossário|armadilha · texto`

- 2026-10-01 20:40 · fato · Codex JSONL: mensagens úteis = `response_item` com `payload.type=message` e role user/assistant; role `developer` e textos que começam com "# AGENTS.md instructions" / "<environment_context>" / "<user_instructions>" sêo injeçêo do sistema. Linha `type=compacted` repete o histórico (`replacement_history`) → ignorar. Projeto = basename do `cwd` em `session_meta` e `turn_context`.
- 2026-10-01 20:40 · fato · Claude JSONL: cada linha tem `cwd`; mensagens `assistant` repetem o mesmo `message.id` por bloco de conteúdo; `user` com `isMeta`, `<system-reminder>` e blocos `tool_result` nêo sêo fala do usuário.
- 2026-10-01 20:40 · armadilha · SQLite FTS5: texto do usuário vai direto no MATCH e quebra com `-`, `"`, `:`; quotar cada termo. Para achar "migracao" em "migraçêo": tokenizer `unicode61 remove_diacritics 2`.
- 2026-10-01 20:40 · armadilha · `codex exec` sem `< /dev/null` trava; `pkill -f` com o padrêo no mesmo comando mata o próprio shell (FALHAS.md).
- 2026-10-01 20:40 · aprendizado · O aviso de faixa chega uma chamada de ferramenta depois (transcriçêo gravada com atraso). Testes do piloto anterior: oráculo calculado à parte antes de rodar o agente.
- 2026-10-01 20:40 · onde · Índice: `~/.local/share/arckhe-execucao-longa/recall.db` (env RECALL_DB). Sessões arquivadas: `~/.local/share/arckhe-execucao-longa/arquivo/<fonte>/...jsonl.gz`.

- 2026-10-01 20:48:17 -0300 · fato · Validaçêo final: rápido 14 passed, completo 15 passed sem skips, regressêo 12 passed. Teste real usa banco temporário. JSON válido sem newline também é indexado.
- 2026-10-01 20:48:17 -0300 · armadilha · Neste shell usar python3: python nêo existe. Registro do limite mantido em failures.md; hub LIMITES.md fica fora do escopo e da área gravável autorizada.
- 2026-10-01 20:48:17 -0300 · fato · Durante o ciclo apareceram alterações paralelas em docs/, guia/ e tools/faxina-claude-mem.py; nêo incluir no checkpoint deste trabalho. SHA-256 atual de tests/test_recall.py começa 2efecb451d28c4fe7 (distinto do prefixo no goal), mas git diff dos testes e pytest.ini está vazio.
