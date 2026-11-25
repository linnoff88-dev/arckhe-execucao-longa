# CLAUDE.md — execucao-longa

Repo de documentaçêo/plano sobre execuções longas de agentes. Conta GitHub: `linnoff88-dev` (autor `linnoff88-dev <linnoff88-dev@gmail.com>`).

- Plano vivo: `docs/PLANO-EXECUCAO-LONGA.md`. Pesquisas datadas em `docs/pesquisa-*-AAAA-MM.md` (nêo reescrever as antigas; criar nova).
- Material original em `docs/origem/` — nêo editar.

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons
- Antes de contestar um número (TTL, preço, multiplicador), conferir primeiro as pesquisas do próprio repo em `docs/` — nêo opinar de memória.
- Nunca `open(f,'w')` e `open(f)` na mesma expressêo (trunca antes de ler); ler para variável, depois escrever — principalmente em arquivo com mudança de outra sessêo.
- Comando ad hoc segue os guardrails do plano: `codex exec` sempre com `< /dev/null` ou prompt por arquivo; nunca `pkill -f <padrêo>` no mesmo comando que contém o padrêo.
- Contar assuntos do índice de handoff só dentro do bloco `handoff-indice:inicio/fim` (ou com `--listar`), nunca com grep no `latest.md` inteiro — o grep pegou linhas de fora do índice e deu 190 em vez de 42.
