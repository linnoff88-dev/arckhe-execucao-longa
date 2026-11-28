# ExecuêÂ§êÂ£o Longa

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![ExecuêÂ§êÂ£o Longa](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

Kit para deixar um agente (Codex `/goal` ou Claude Code `/goal`) trabalhando por horas **sem perder o rumo**: objetivo com prova de pronto, estado em arquivos e regras de parada.

ê°Å¸ââ Guia visual: **https://linnoff88-dev.github.io/

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=Jv9QHUQQi0Q

## Em 5 passos

**1. Crie a pasta da execuêÂ§êÂ£o no seu projeto**
```bash
~/projetos/arckhe-execucao-longa/tools/novo-longrun.sh ~/projetos/meu-projeto meu-objetivo
# ê¢â â meu-projeto/longrun/2026-10-01-meu-objetivo/ com goal, plan, state, progress, failures, decisions e canal (notas do que a compactaêÂ§êÂ£o perde)
```

**2. Preencha o `goal.md`** ê¢â¬â resultado em uma frase + critêÂ©rios no formato `comando ê¢â â saêÂ­da esperada`, cobrindo:
- **funêÂ§êÂ£o** (faz o que devia) êÂ· **regressêÂ£o** (nêÂ£o quebrou o resto) êÂ· **limite** (nêÂ£o mexeu onde nêÂ£o devia)
- mêÂ­nimo **nêÂ­vel 3**: nêÂ£o dêÂ¡ para cumprir por atalho (ex.: "0 falhas **e** ê¢â°Â¥ 48 testes **e** `tests/` intocado", nêÂ£o sêÂ³ "0 falhas")

**3. Inicie o goal**
- Codex: `codex` ê¢â â cole `templates/prompt-goal-codex.md` preenchido em `/goal`
- Claude Code: `/goal` com `templates/prompt-goal-claude.md` ê¢â¬â a prova tem que **aparecer na saêÂ­da** (o avaliador sêÂ³ lêÂª a conversa)

**4. Acompanhe sem interromper** ê¢â¬â `/goals`, `/goal pause|resume`, `/side` (Codex). Pare e intervenha se:
- 3 ciclos sem avanêÂ§o mensurêÂ¡vel;
- o agente repete "vou terminar e commitar" sem terminar, ou reabre item jêÂ¡ feito (contexto degradou);
- 3êÂª compactaêÂ§êÂ£o na mesma sessêÂ£o ê¢â â handoff + sessêÂ£o nova.

**5. Feche e meêÂ§a** ê¢â¬â `state.md` diz "concluêÂ­do", vocêÂª roda o teste final por conta prêÂ³pria, e:
```bash
python3 ~/projetos/arckhe-execucao-longa/tools/medir-sessao.py <sessêÂ£o.jsonl>             # duraêÂ§êÂ£o, compactaêÂ§êÂµes, tokens, cache
python3 ~/projetos/arckhe-execucao-longa/tools/medir-sessao.py <sessêÂ£o.jsonl> --json --por-turno
```

**Prefere que rode sozinho?** No lugar do passo 3, ponha `prompt.md` + `loop.env` na pasta (copie de [`longrun/2026-10-01-medir-sessao/`](longrun/2026-10-01-medir-sessao/)) e rode `tools/loop-longrun.sh <pasta>`. Cada ciclo êÂ© um `codex exec` com teto; quem decide continuar êÂ© o teste, e o loop para sozinho (concluêÂ­do, estagnaêÂ§êÂ£o ou teto).

## Instalar uma vez por mêÂ¡quina

1. Clone em `~/projetos/execucao-longa`.
2. Cole [`templates/AGENTS-long-run.md`](templates/AGENTS-long-run.md) no `CLAUDE.md` e no `AGENTS.md` globais ê¢â¬â o agente passa a seguir o mêÂ©todo sem ser lembrado.
3. Instale as skills `session-handoff` e `prime` do **[skillmanager3x](https://linnoff88-dev.github.io/ ([repo](https://github.com/linnoff88-dev/skillmanager3x); mesma versêÂ£o do kit [agente-claude-codex](https://github.com/linnoff88-dev/agente-claude-codex) 1.5.2): `cp -r skill/pt/session-handoff skill/pt/prime ~/.claude/skills/`. O hook sêÂ³ **pede** o handoff; quem grava (`handoff-grava.py`, `latest.md` como êÂ­ndice de abertos) e quem retoma (`/prime`) sêÂ£o essas skills. Desde a 1.5.2 o handoff se confere: o script grava o commit e o sha256 dos arquivos (`handoff-grava.py --conferir` acusa handoff velho), todo `[confirmed]` aponta commit, teste ou arquivo, e 5 perguntas-teste deixam o `/prime` mostrar quanto recuperou (N/5).
4. No `~/.claude/settings.json`, ligue `tools/hook-longrun.sh` em `PreCompact`, `SessionStart` (matcher `compact|resume|clear`), `PostToolUse`, `UserPromptSubmit` e `Stop`. Ele avisa o agente por **faixa de contexto**, medida sobre o **ponto em que o Claude Code compacta** (~967 mil nos modelos de 1M, como diz a documentaêÂ§êÂ£o do Claude Code; `CLAUDE_CODE_AUTO_COMPACT_WINDOW` ou `LONGRUN_TETO` mudam. As compactaêÂ§êÂµes de 200ê¢â¬â575 mil vistas nos registros eram por **ociosidade**, ~55 min parado, nêÂ£o por tamanho): ~50% ê¢â â anotar no `canal.md`; ~70% ê¢â â atualizar o estado e `/compact`; ~85% ê¢â â `/session-handoff` + sessêÂ£o nova + `/prime`. TambêÂ©m manda reler o estado depois de compactar ou retomar. **Em qualquer sessêÂ£o** (mesmo sem execuêÂ§êÂ£o longa), em ~70% e ~85% pede ao agente que grave o handoff sozinho (skill `session-handoff`) e, depois de uma compactaêÂ§êÂ£o, que releia o handoff recente junto com o resumo (ou grave um, se nêÂ£o houver; estudo em `docs/compactacao-x-handoff-2026-10-15.md`), enquanto o cache ainda estêÂ¡ quente, e **confere** na transcriêÂ§êÂ£o se o arquivo foi gravado em `handoffs/history/` (cobra atêÂ© 2 vezes e avisa "handoff conferido" ou "NêÆO foi gravado"). Na 3êÂª compactaêÂ§êÂ£o da sessêÂ£o pede sessêÂ£o nova. Depois de mais de 60 min parado com contexto acima de 150 mil, **bloqueia uma vez** a mensagem e avisa que o cache venceu (reenviar continua; `/clear` comeêÂ§a limpo e a sessêÂ£o nova jêÂ¡ aponta o êÂºltimo handoff). **Desde a 1.7.1** o aviso traz o comando com o handoff gravado **por esta sessêÂ£o** (`/prime handoffs/history/<arquivo>.md`, lido da saêÂ­da do `handoff-grava.py` na transcriêÂ§êÂ£o), porque outra sessêÂ£o pode ter gravado um mais novo no mesmo projeto. **Handoff por ociosidade (1.5.1, evento `Stop`):** ao fim de cada resposta, com contexto ê¢â°Â¥ 200 mil tokens e a pasta `handoffs/`, o hook sêÂ³ **agenda** (timer `systemd-run --user`, um por sessêÂ£o, refeito a cada resposta) uma conferêÂªncia para daqui a 45 min (desde a 1.9.6; era 30, e a compactaêÂ§êÂ£o por ociosidade vem por volta dos 54 min). Se a sessêÂ£o continuar parada, sem handoff recente e com o cache de 1 h valendo (< 55 min), ele grava o handoff numa **cêÂ³pia** da sessêÂ£o (`claude -p --resume --fork-session`, mesmo modelo, cache quente) que sêÂ³ pode rodar o `handoff-grava.py` e ler arquivos; registro em `~/.local/state/arckhe-execucao-longa/ocioso.log`, e o aviso de cache vencido cita o handoff gravado. Quem estêÂ¡ trabalhando nêÂ£o êÂ© mais interrompido: o pedido "Handoff contêÂ­nuo" da 1.1ê¢â¬â1.4 (a cada 30 min de trabalho) fica desligado (`LONGRUN_CONTINUO_TOKENS=200000` religa). **Desde a 1.8.2**, quem volta antes de 1 h (sem o bloqueio da pausa) vêÂª na primeira mensagem uma linha, sem bloquear: "Handoff gravado sozinho êÂ s HH:MMê¢â¬Â¦ para recomeêÂ§ar limpo: /clear e depois /prime <arquivo>". Aparece uma vez por handoff automêÂ¡tico. Nos avisos, `/clear` e `/prime <arquivo>` vêÂªm em linhas separadas (1.8.3). **Desde a 1.8.6** o resumo de ausêÂªncia que o Claude Code grava quando vocêÂª troca de foco (`away_summary`) e comandos locais como `/exit` nêÂ£o contam mais como "a sessêÂ£o andou", e sêÂ³ vale como handoff recente o gravado atêÂ© 5 min antes da êÂºltima resposta (antes, um handoff de 30 min atrêÂ¡s deixava o fim do trabalho de fora). Ajustes: `LONGRUN_OCIOSO_MIN`, `LONGRUN_OCIOSO_TOKENS` (0 desliga), `LONGRUN_CACHE_MIN`. E ponha `"cleanupPeriodDays": 365` (o padrêÂ£o de 30 dias apaga as transcriêÂ§êÂµes). **MediêÂ§êÂ£o de retomada (1.6.1):** se o handoff mais novo do projeto tem a seêÂ§êÂ£o "Perguntas-teste" (kit agente-claude-codex 1.5.2+), depois de compactar, de `--resume` e no reenvio depois da pausa com cache vencido, o hook pede ao agente as 5 respostas **de memêÂ³ria, antes de abrir o handoff**; ele manda as respostas para `tools/nota-retomada.py`, que **dêÂ¡ a nota pelas chaves das perguntas** (1.10.6; antes o prêÂ³prio agente se dava a nota), guarda as respostas para auditar e separa erro por handoff desatualizado (a fonte mudou) de informaêÂ§êÂ£o perdida na retomada. Na sessêÂ£o limpa, pede a nota do `/prime`. `python3 tools/nota-retomada.py --relatorio` mostra o acerto e o contexto por modo (compactada, retomada, continuada, prime); `LONGRUN_MEDIR=0` desliga. **Desde a 1.7.2** a mediêÂ§êÂ£o de compactada, retomada e continuada usa sêÂ³ o handoff gravado **por esta sessêÂ£o**; se ela nêÂ£o gravou nenhum, nêÂ£o pede nota (antes pegava o mais novo do projeto, que podia ser de outra sessêÂ£o). **êÂndice de abertos (1.2.0):** com o `latest.md` no formato êÂ­ndice (gravado pelo `handoff-grava.py` da skill session-handoff, kit agente-claude-codex 1.4.1+, distribuêÂ­da tambêÂ©m pelo skillmanager3x), a sessêÂ£o limpa lista todos os trabalhos abertos do projeto, nêÂ£o sêÂ³ o êÂºltimo; e avisa snapshot com carimbo no nome posterior êÂ  gravaêÂ§êÂ£o (carimbo inventado).
5. Vigia: copie `tools/systemd/longrun-vigia.*` para `~/.config/systemd/user/` e rode `systemctl --user enable --now longrun-vigia.timer` (alerta execuêÂ§êÂ£o parada ou ociosa).
6. Crons que chamam agente: `flock -n <lock> timeout <teto> <script>`.

## "SessêÂ£o parada hêÂ¡ Xh: o cache venceu" ê¢â¬â nêÂ£o êÂ© erro

Ao voltar para uma sessêÂ£o parada hêÂ¡ mais de 60 min com contexto acima de 150 mil tokens, o hook (`UserPromptSubmit`, funêÂ§êÂ£o `pausa` em `tools/hook-longrun.py`) **segura a primeira mensagem uma vez**. O cache do prompt dura ~1 h; depois disso, a prêÂ³xima mensagem relêÂª a conversa inteira sem cache e gasta muito do limite. O aviso deixa vocêÂª escolher antes de pagar.

Exemplo real (sessêÂ£o parada hêÂ¡ 5h33 com 220 mil tokens):

```
ê¢âÂ UserPromptSubmit operation blocked by hook:
  SessêÂ£o parada hêÂ¡ 5h33: o cache venceu e esta mensagem vai reprocessar ~220 mil tokens do seu limite.
  Para continuar aqui, reenvie a mensagem. Para comeêÂ§ar limpo: /clear e depois /prime
  (o êÂºltimo handoff do projeto êÂ© indicado na abertura).

  Original prompt: ficou muito ruim, a movimentaêÂ§êÂ£o da apresentaêÂ§êÂ£o...
```

O que fazer:

- **Continuar nesta sessêÂ£o:** reenvie a mesma mensagem. Passa direto (o bloqueio vale uma vez por pausa e fica gravado no estado da sessêÂ£o).
- **ComeêÂ§ar leve (recomendado):** `/clear` e depois `/prime`. A sessêÂ£o nova lêÂª o êÂºltimo handoff e repete o pedido com ~20 mil tokens em vez de 220 mil.

Cada sessêÂ£o êÂ© contada êÂ  parte: duas sessêÂµes paradas mostram o aviso uma vez cada. Ajuste por variêÂ¡vel de ambiente:

| VariêÂ¡vel | PadrêÂ£o | Efeito |
|---|---|---|
| `LONGRUN_PAUSA_MIN` | `60` | minutos parado antes de segurar (ex.: `120`) |
| `LONGRUN_PAUSA_TOKENS` | `150000` | contexto mêÂ­nimo para segurar; `0` desliga a trava |

## Cache, handoff automêÂ¡tico e compactaêÂ§êÂ£o: como funciona

**Quanto custa voltar a uma sessêÂ£o parada.** A cada mensagem, o Claude Code reenvia a conversa inteira. Com o cache quente (atêÂ© ~1 h desde a êÂºltima resposta), essa releitura sai por ~10% do preêÂ§o normal de entrada. Depois de 1 h o cache vence: a prêÂ³xima mensagem reprocessa tudo e grava o cache de novo (~2êâ o preêÂ§o normal, cerca de 20êâ uma mensagem com cache quente). Numa sessêÂ£o em 48% do contexto, sêÂ£o ~480 mil tokens relidos de uma vez. Na assinatura isso nêÂ£o vira dinheiro, mas sai da cota de uso (limite de 5 h e semanal). Paga-se uma vez sêÂ³: as mensagens seguintes voltam a ser baratas.

**Por isso o handoff tem hora certa.** Gravado com o cache quente, o handoff custa uma mensagem barata. Pedido depois que o cache venceu, ele prêÂ³prio paga a releitura cheia. O `/compact` custa o mesmo, porque tambêÂ©m lêÂª tudo. Se o trabalho jêÂ¡ estêÂ¡ em arquivos (commits, pendêÂªncias, CLAUDE.md), dêÂ¡ para fazer `/clear` + `/prime` sem handoff, e sai barato, porque o prime lêÂª sêÂ³ o necessêÂ¡rio. SêÂ³ vale pagar a releitura quando hêÂ¡ decisêÂµes que ficaram apenas na conversa.

**Handoff automêÂ¡tico por ociosidade.** O agente sêÂ³ roda quando chega uma mensagem, e os hooks disparam por evento, nêÂ£o por relêÂ³gio: sem ajuda, nada grava o handoff enquanto vocêÂª estêÂ¡ em outra coisa. O `tools/hook-longrun.py` resolve isso no evento `Stop`:

1. Ao fim de cada resposta, com contexto ê¢â°Â¥ 200 mil tokens (~20% da janela de 1M) e a pasta `handoffs/` no projeto, agenda um timer (`systemd-run --user`, um por sessêÂ£o, refeito a cada resposta) para daqui a 45 min.
2. Quando o timer dispara, o hook confere trêÂªs coisas: a sessêÂ£o continua parada, nêÂ£o hêÂ¡ handoff desta sessêÂ£o gravado atêÂ© 5 min antes da êÂºltima resposta, e o cache ainda vale (< 55 min).
3. Se as trêÂªs baterem, grava o handoff numa **cêÂ³pia** da sessêÂ£o (`claude -p --resume --fork-session`, mesmo modelo, pela assinatura). A cêÂ³pia lêÂª com o cache quente e sêÂ³ pode rodar o `handoff-grava.py` e ler arquivos. A sessêÂ£o aberta nêÂ£o êÂ© tocada.
4. Cada conferêÂªncia fica registrada em `~/.local/state/arckhe-execucao-longa/ocioso.log` (gravou, ou por que nêÂ£o gravou).

**Linha do tempo de uma sessêÂ£o parada:**

| Tempo parado | O que acontece |
|---|---|
| 0 | a resposta termina e o timer de 45 min êÂ© agendado |
| 3ê¢â¬â12 min | se vocêÂª trocou de foco, o Claude Code grava um "resumo de ausêÂªncia" (`away_summary`) na conversa; isso **nêÂ£o** conta como atividade |
| 45 min | handoff gravado na cêÂ³pia, com o cache quente |
| ~54 min | o Claude Code compacta sozinho por ociosidade (sêÂ³ acima de ~200 mil tokens), ainda com o cache quente |
| 60 min | o cache vence |
| ao voltar | se compactou: a conversa segue do resumo, barata, e o hook pede para reler o handoff junto. Se nêÂ£o compactou e passou de 60 min: o hook segura a primeira mensagem uma vez (seêÂ§êÂ£o anterior) e mostra `/clear` + `/prime <handoff desta sessêÂ£o>` |

**Por que 45 min e nêÂ£o 50.** A compactaêÂ§êÂ£o por ociosidade vem entre 53 e 58 min, e a cêÂ³pia leva 30ê¢â¬â60 s mais a partida do Claude. Aos 50 min ela pode chegar depois do resumo ou passar do limite de 55 min do cache. O custo êÂ© o mesmo a qualquer hora antes de 1 h (uma leitura com o cache quente); 45 deixa folga.

**A compactaêÂ§êÂ£o automêÂ¡tica nêÂ£o substitui o handoff.** O resumo perde detalhe (decisêÂµes, arquivos, o que nêÂ£o fazer), e ela nem sempre acontece. Em 18/10/2026, uma sessêÂ£o parada com 480 mil tokens nêÂ£o foi compactada, e a volta pagou a releitura cheia. O handoff aos 45 min êÂ© a proteêÂ§êÂ£o; a compactaêÂ§êÂ£o êÂ© bêÂ´nus quando vem.

**O que jêÂ¡ fez o handoff automêÂ¡tico falhar** (corrigido na 1.8.5 e na 1.8.6):

- **Data do arquivo.** O Claude Code acrescenta linhas sem carimbo depois da resposta, e o hook lia isso como "a sessêÂ£o andou". Agora ele decide pela êÂºltima linha com carimbo.
- **Troca de foco e `/exit`.** O `away_summary` e os comandos locais têÂªm carimbo e tambêÂ©m pareciam atividade: 7 sessêÂµes de 16/10 ficaram sem handoff. Agora sêÂ³ contam mensagens do usuêÂ¡rio e respostas do agente.
- **Handoff velho contando como recente.** Um handoff das 07:38 cobria uma resposta das 08:06, e a meia hora final se perdia. Agora sêÂ³ vale o handoff gravado atêÂ© 5 min antes da êÂºltima resposta. Se o cache vencer com um handoff automêÂ¡tico anterior ao êÂºltimo trabalho, o aviso diz isso, em vez de "nenhum handoff".

| VariêÂ¡vel | PadrêÂ£o | Efeito |
|---|---|---|
| `LONGRUN_OCIOSO_MIN` | `45` | minutos parado antes de gravar (nêÂ£o passe de ~45) |
| `LONGRUN_OCIOSO_TOKENS` | `200000` | contexto mêÂ­nimo para gravar; `0` desliga |
| `LONGRUN_CACHE_MIN` | `55` | depois disso a cêÂ³pia nêÂ£o roda (o cache jêÂ¡ estaria frio) |

## Use quando / nêÂ£o use quando

| ê¢Åâ¦ Use | ê¢ÂÅ NêÂ£o use (ou quebre em sessêÂµes menores) |
|---|---|
| Um objetivo, testêÂ¡vel por comando | Objetivo muda no meio |
| Trabalho local e reversêÂ­vel | Passos pagos/irreversêÂ­veis no caminho (viram portêÂ£o humano) |
| DêÂ¡ para medir progresso a cada ciclo | NêÂ£o hêÂ¡ como verificar alêÂ©m de "parece bom" |

Muitas tarefas pequenas e um backlog que cresce? Use o **modo fila** (plano êÂ§5.4).

## O que tem aqui

| | |
|---|---|
| [`tools/novo-longrun.sh`](tools/novo-longrun.sh) | Cria a pasta `longrun/` de uma execuêÂ§êÂ£o a partir dos templates |
| [`tools/loop-longrun.sh`](tools/loop-longrun.sh) | LaêÂ§o headless: ciclos de `codex exec` com flock, timeout e teto de memêÂ³ria; o teste decide; para por estagnaêÂ§êÂ£o |
| [`tools/medir-sessao.py`](tools/medir-sessao.py) | Mede uma sessêÂ£o (Codex ou Claude): duraêÂ§êÂ£o, compactaêÂ§êÂµes, tokens, cache, saêÂ­da de ferramenta, curva por turno |
| [`tools/hook-longrun.sh`](tools/hook-longrun.sh) | Hook do Claude Code: faixas de contexto (50/70/85% do ponto de compactaêÂ§êÂ£o), handoff conferido, aviso de cache vencido, salvar antes de compactar e reler depois |
| [`tools/vigia.py`](tools/vigia.py) | Vigia (timer a cada 10 min): avisa execuêÂ§êÂ£o parada, parada sem aviso ou ociosa |
| [`tools/arquivar-sessoes.py`](tools/arquivar-sessoes.py) | Higiene: relatêÂ³rio do espaêÂ§o das sessêÂµes antigas; `--aplicar` comprime, `--restaurar` devolve |
| [`tools/recall.py`](tools/recall.py) | Comando `recall`: busca em tudo o que foi dito com o Codex e o Claude (êÂ­ndice SQLite FTS5, reindexado de hora em hora) |
| [`tools/faxina-claude-mem.py`](tools/faxina-claude-mem.py) | Faxina do claude-mem com backup: fila antiga, sessêÂµes presas, logs |
| [`templates/`](templates/) | `goal.md` (com escala de critêÂ©rios), `state/plan/progress/failures/decisions.md`, prompts `/goal` e o trecho LONG-RUN para `AGENTS.md`/`CLAUDE.md` |
| [`longrun/2026-10-01-medir-sessao/`](longrun/2026-10-01-medir-sessao/) | Exemplo real: o piloto que construiu o `medir-sessao.py` em 1 ciclo |
| [Plano](docs/PLANO-EXECUCAO-LONGA.md) | O mêÂ©todo completo: critêÂ©rios (êÂ§3.1), arquivos de estado, receitas, modo fila, guardrails, fases e liêÂ§êÂµes do piloto |
| [F7 retrospectiva](docs/experimento-f7-retrospectivo-2026-10.md) | Curva de cache e custo por turno em 3 sessêÂµes reais + protocolo do experimento |
| [Pesquisa julê¢â¬âout/2026](docs/pesquisa-web-2026-10.md) | O que mudou no Codex, Claude Code e outros, com fontes |
| [Pesquisa `/goal`, contexto e fila](docs/pesquisa-goal-contexto-fila-2026-10.md) | DeterioraêÂ§êÂ£o de contexto, cache entre ciclos, modo fila (Symphony/Linear) |
| [Pesquisa memêÂ³ria: claude-mem e banco](docs/pesquisa-memoria-claude-mem-2026-10.md) | O claude-mem funciona? Serve para os projetos? SugestêÂ£o de êÂ­ndice SQLite FTS5 (recall) ê¢â¬â proposta F8/F9 |
| [`docs/origem/`](docs/origem/) | Material que originou o projeto |

Status: F0ê¢â¬âF5 feitas; F6 pronta (nêÂ£o aplicada); F7 com curva retrospectiva, experimento prospectivo pendente. F8 (recall) e F9 (faxina do claude-mem) feitas. Detalhes no êÂ§8 do plano.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>