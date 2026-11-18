# ExecuÃ§Ã£o Longa

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![ExecuÃ§Ã£o Longa](guia/assets/banner.jpg)](https://inematds.github.io/execucao-longa/guia/)

Kit para deixar um agente (Codex `/goal` ou Claude Code `/goal`) trabalhando por horas **sem perder o rumo**: objetivo com prova de pronto, estado em arquivos e regras de parada.

ðŸ“– Guia visual: **https://inematds.github.io/execucao-longa/guia/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/watch?v=Jv9QHUQQi0Q

## Em 5 passos

**1. Crie a pasta da execuÃ§Ã£o no seu projeto**
```bash
~/projetos/execucao-longa/tools/novo-longrun.sh ~/projetos/meu-projeto meu-objetivo
# â†’ meu-projeto/longrun/2026-10-01-meu-objetivo/ com goal, plan, state, progress, failures, decisions e canal (notas do que a compactaÃ§Ã£o perde)
```

**2. Preencha o `goal.md`** â€” resultado em uma frase + critÃ©rios no formato `comando â†’ saÃ­da esperada`, cobrindo:
- **funÃ§Ã£o** (faz o que devia) Â· **regressÃ£o** (nÃ£o quebrou o resto) Â· **limite** (nÃ£o mexeu onde nÃ£o devia)
- mÃ­nimo **nÃ­vel 3**: nÃ£o dÃ¡ para cumprir por atalho (ex.: "0 falhas **e** â‰¥ 48 testes **e** `tests/` intocado", nÃ£o sÃ³ "0 falhas")

**3. Inicie o goal**
- Codex: `codex` â†’ cole `templates/prompt-goal-codex.md` preenchido em `/goal`
- Claude Code: `/goal` com `templates/prompt-goal-claude.md` â€” a prova tem que **aparecer na saÃ­da** (o avaliador sÃ³ lÃª a conversa)

**4. Acompanhe sem interromper** â€” `/goals`, `/goal pause|resume`, `/side` (Codex). Pare e intervenha se:
- 3 ciclos sem avanÃ§o mensurÃ¡vel;
- o agente repete "vou terminar e commitar" sem terminar, ou reabre item jÃ¡ feito (contexto degradou);
- 3Âª compactaÃ§Ã£o na mesma sessÃ£o â†’ handoff + sessÃ£o nova.

**5. Feche e meÃ§a** â€” `state.md` diz "concluÃ­do", vocÃª roda o teste final por conta prÃ³pria, e:
```bash
python3 ~/projetos/execucao-longa/tools/medir-sessao.py <sessÃ£o.jsonl>             # duraÃ§Ã£o, compactaÃ§Ãµes, tokens, cache
python3 ~/projetos/execucao-longa/tools/medir-sessao.py <sessÃ£o.jsonl> --json --por-turno
```

**Prefere que rode sozinho?** No lugar do passo 3, ponha `prompt.md` + `loop.env` na pasta (copie de [`longrun/2026-10-01-medir-sessao/`](longrun/2026-10-01-medir-sessao/)) e rode `tools/loop-longrun.sh <pasta>`. Cada ciclo Ã© um `codex exec` com teto; quem decide continuar Ã© o teste, e o loop para sozinho (concluÃ­do, estagnaÃ§Ã£o ou teto).

## Instalar uma vez por mÃ¡quina

1. Clone em `~/projetos/execucao-longa`.
2. Cole [`templates/AGENTS-long-run.md`](templates/AGENTS-long-run.md) no `CLAUDE.md` e no `AGENTS.md` globais â€” o agente passa a seguir o mÃ©todo sem ser lembrado.
3. Instale as skills `session-handoff` e `prime` do **[skillmanager3x](https://inematds.github.io/skillmanager3x/guia/)** ([repo](https://github.com/inematds/skillmanager3x); mesma versÃ£o do kit [agente-claude-codex](https://github.com/inematds/agente-claude-codex) 1.5.2): `cp -r skill/pt/session-handoff skill/pt/prime ~/.claude/skills/`. O hook sÃ³ **pede** o handoff; quem grava (`handoff-grava.py`, `latest.md` como Ã­ndice de abertos) e quem retoma (`/prime`) sÃ£o essas skills. Desde a 1.5.2 o handoff se confere: o script grava o commit e o sha256 dos arquivos (`handoff-grava.py --conferir` acusa handoff velho), todo `[confirmed]` aponta commit, teste ou arquivo, e 5 perguntas-teste deixam o `/prime` mostrar quanto recuperou (N/5).
4. No `~/.claude/settings.json`, ligue `tools/hook-longrun.sh` em `PreCompact`, `SessionStart` (matcher `compact|resume|clear`), `PostToolUse`, `UserPromptSubmit` e `Stop`. Ele avisa o agente por **faixa de contexto**, medida sobre o **ponto em que o Claude Code compacta** (~967 mil nos modelos de 1M, como diz a documentaÃ§Ã£o do Claude Code; `CLAUDE_CODE_AUTO_COMPACT_WINDOW` ou `LONGRUN_TETO` mudam. As compactaÃ§Ãµes de 200â€“575 mil vistas nos registros eram por **ociosidade**, ~55 min parado, nÃ£o por tamanho): ~50% â†’ anotar no `canal.md`; ~70% â†’ atualizar o estado e `/compact`; ~85% â†’ `/session-handoff` + sessÃ£o nova + `/prime`. TambÃ©m manda reler o estado depois de compactar ou retomar. **Em qualquer sessÃ£o** (mesmo sem execuÃ§Ã£o longa), em ~70% e ~85% pede ao agente que grave o handoff sozinho (skill `session-handoff`) e, depois de uma compactaÃ§Ã£o, que releia o handoff recente junto com o resumo (ou grave um, se nÃ£o houver; estudo em `docs/compactacao-x-handoff-2026-10-15.md`), enquanto o cache ainda estÃ¡ quente, e **confere** na transcriÃ§Ã£o se o arquivo foi gravado em `handoffs/history/` (cobra atÃ© 2 vezes e avisa "handoff conferido" ou "NÃƒO foi gravado"). Na 3Âª compactaÃ§Ã£o da sessÃ£o pede sessÃ£o nova. Depois de mais de 60 min parado com contexto acima de 150 mil, **bloqueia uma vez** a mensagem e avisa que o cache venceu (reenviar continua; `/clear` comeÃ§a limpo e a sessÃ£o nova jÃ¡ aponta o Ãºltimo handoff). **Desde a 1.7.1** o aviso traz o comando com o handoff gravado **por esta sessÃ£o** (`/prime handoffs/history/<arquivo>.md`, lido da saÃ­da do `handoff-grava.py` na transcriÃ§Ã£o), porque outra sessÃ£o pode ter gravado um mais novo no mesmo projeto. **Handoff por ociosidade (1.5.1, evento `Stop`):** ao fim de cada resposta, com contexto â‰¥ 200 mil tokens e a pasta `handoffs/`, o hook sÃ³ **agenda** (timer `systemd-run --user`, um por sessÃ£o, refeito a cada resposta) uma conferÃªncia para daqui a 45 min (desde a 1.9.6; era 30, e a compactaÃ§Ã£o por ociosidade vem por volta dos 54 min). Se a sessÃ£o continuar parada, sem handoff recente e com o cache de 1 h valendo (< 55 min), ele grava o handoff numa **cÃ³pia** da sessÃ£o (`claude -p --resume --fork-session`, mesmo modelo, cache quente) que sÃ³ pode rodar o `handoff-grava.py` e ler arquivos; registro em `~/.local/state/execucao-longa/ocioso.log`, e o aviso de cache vencido cita o handoff gravado. Quem estÃ¡ trabalhando nÃ£o Ã© mais interrompido: o pedido "Handoff contÃ­nuo" da 1.1â€“1.4 (a cada 30 min de trabalho) fica desligado (`LONGRUN_CONTINUO_TOKENS=200000` religa). **Desde a 1.8.2**, quem volta antes de 1 h (sem o bloqueio da pausa) vÃª na primeira mensagem uma linha, sem bloquear: "Handoff gravado sozinho Ã s HH:MMâ€¦ para recomeÃ§ar limpo: /clear e depois /prime <arquivo>". Aparece uma vez por handoff automÃ¡tico. Nos avisos, `/clear` e `/prime <arquivo>` vÃªm em linhas separadas (1.8.3). **Desde a 1.8.6** o resumo de ausÃªncia que o Claude Code grava quando vocÃª troca de foco (`away_summary`) e comandos locais como `/exit` nÃ£o contam mais como "a sessÃ£o andou", e sÃ³ vale como handoff recente o gravado atÃ© 5 min antes da Ãºltima resposta (antes, um handoff de 30 min atrÃ¡s deixava o fim do trabalho de fora). Ajustes: `LONGRUN_OCIOSO_MIN`, `LONGRUN_OCIOSO_TOKENS` (0 desliga), `LONGRUN_CACHE_MIN`. E ponha `"cleanupPeriodDays": 365` (o padrÃ£o de 30 dias apaga as transcriÃ§Ãµes). **MediÃ§Ã£o de retomada (1.6.1):** se o handoff mais novo do projeto tem a seÃ§Ã£o "Perguntas-teste" (kit agente-claude-codex 1.5.2+), depois de compactar, de `--resume` e no reenvio depois da pausa com cache vencido, o hook pede ao agente as 5 respostas **de memÃ³ria, antes de abrir o handoff**; ele manda as respostas para `tools/nota-retomada.py`, que **dÃ¡ a nota pelas chaves das perguntas** (1.10.6; antes o prÃ³prio agente se dava a nota), guarda as respostas para auditar e separa erro por handoff desatualizado (a fonte mudou) de informaÃ§Ã£o perdida na retomada. Na sessÃ£o limpa, pede a nota do `/prime`. `python3 tools/nota-retomada.py --relatorio` mostra o acerto e o contexto por modo (compactada, retomada, continuada, prime); `LONGRUN_MEDIR=0` desliga. **Desde a 1.7.2** a mediÃ§Ã£o de compactada, retomada e continuada usa sÃ³ o handoff gravado **por esta sessÃ£o**; se ela nÃ£o gravou nenhum, nÃ£o pede nota (antes pegava o mais novo do projeto, que podia ser de outra sessÃ£o). **Ãndice de abertos (1.2.0):** com o `latest.md` no formato Ã­ndice (gravado pelo `handoff-grava.py` da skill session-handoff, kit agente-claude-codex 1.4.1+, distribuÃ­da tambÃ©m pelo skillmanager3x), a sessÃ£o limpa lista todos os trabalhos abertos do projeto, nÃ£o sÃ³ o Ãºltimo; e avisa snapshot com carimbo no nome posterior Ã  gravaÃ§Ã£o (carimbo inventado).
5. Vigia: copie `tools/systemd/longrun-vigia.*` para `~/.config/systemd/user/` e rode `systemctl --user enable --now longrun-vigia.timer` (alerta execuÃ§Ã£o parada ou ociosa).
6. Crons que chamam agente: `flock -n <lock> timeout <teto> <script>`.

## "SessÃ£o parada hÃ¡ Xh: o cache venceu" â€” nÃ£o Ã© erro

Ao voltar para uma sessÃ£o parada hÃ¡ mais de 60 min com contexto acima de 150 mil tokens, o hook (`UserPromptSubmit`, funÃ§Ã£o `pausa` em `tools/hook-longrun.py`) **segura a primeira mensagem uma vez**. O cache do prompt dura ~1 h; depois disso, a prÃ³xima mensagem relÃª a conversa inteira sem cache e gasta muito do limite. O aviso deixa vocÃª escolher antes de pagar.

Exemplo real (sessÃ£o parada hÃ¡ 5h33 com 220 mil tokens):

```
â— UserPromptSubmit operation blocked by hook:
  SessÃ£o parada hÃ¡ 5h33: o cache venceu e esta mensagem vai reprocessar ~220 mil tokens do seu limite.
  Para continuar aqui, reenvie a mensagem. Para comeÃ§ar limpo: /clear e depois /prime
  (o Ãºltimo handoff do projeto Ã© indicado na abertura).

  Original prompt: ficou muito ruim, a movimentaÃ§Ã£o da apresentaÃ§Ã£o...
```

O que fazer:

- **Continuar nesta sessÃ£o:** reenvie a mesma mensagem. Passa direto (o bloqueio vale uma vez por pausa e fica gravado no estado da sessÃ£o).
- **ComeÃ§ar leve (recomendado):** `/clear` e depois `/prime`. A sessÃ£o nova lÃª o Ãºltimo handoff e repete o pedido com ~20 mil tokens em vez de 220 mil.

Cada sessÃ£o Ã© contada Ã  parte: duas sessÃµes paradas mostram o aviso uma vez cada. Ajuste por variÃ¡vel de ambiente:

| VariÃ¡vel | PadrÃ£o | Efeito |
|---|---|---|
| `LONGRUN_PAUSA_MIN` | `60` | minutos parado antes de segurar (ex.: `120`) |
| `LONGRUN_PAUSA_TOKENS` | `150000` | contexto mÃ­nimo para segurar; `0` desliga a trava |

## Cache, handoff automÃ¡tico e compactaÃ§Ã£o: como funciona

**Quanto custa voltar a uma sessÃ£o parada.** A cada mensagem, o Claude Code reenvia a conversa inteira. Com o cache quente (atÃ© ~1 h desde a Ãºltima resposta), essa releitura sai por ~10% do preÃ§o normal de entrada. Depois de 1 h o cache vence: a prÃ³xima mensagem reprocessa tudo e grava o cache de novo (~2Ã— o preÃ§o normal, cerca de 20Ã— uma mensagem com cache quente). Numa sessÃ£o em 48% do contexto, sÃ£o ~480 mil tokens relidos de uma vez. Na assinatura isso nÃ£o vira dinheiro, mas sai da cota de uso (limite de 5 h e semanal). Paga-se uma vez sÃ³: as mensagens seguintes voltam a ser baratas.

**Por isso o handoff tem hora certa.** Gravado com o cache quente, o handoff custa uma mensagem barata. Pedido depois que o cache venceu, ele prÃ³prio paga a releitura cheia. O `/compact` custa o mesmo, porque tambÃ©m lÃª tudo. Se o trabalho jÃ¡ estÃ¡ em arquivos (commits, pendÃªncias, CLAUDE.md), dÃ¡ para fazer `/clear` + `/prime` sem handoff, e sai barato, porque o prime lÃª sÃ³ o necessÃ¡rio. SÃ³ vale pagar a releitura quando hÃ¡ decisÃµes que ficaram apenas na conversa.

**Handoff automÃ¡tico por ociosidade.** O agente sÃ³ roda quando chega uma mensagem, e os hooks disparam por evento, nÃ£o por relÃ³gio: sem ajuda, nada grava o handoff enquanto vocÃª estÃ¡ em outra coisa. O `tools/hook-longrun.py` resolve isso no evento `Stop`:

1. Ao fim de cada resposta, com contexto â‰¥ 200 mil tokens (~20% da janela de 1M) e a pasta `handoffs/` no projeto, agenda um timer (`systemd-run --user`, um por sessÃ£o, refeito a cada resposta) para daqui a 45 min.
2. Quando o timer dispara, o hook confere trÃªs coisas: a sessÃ£o continua parada, nÃ£o hÃ¡ handoff desta sessÃ£o gravado atÃ© 5 min antes da Ãºltima resposta, e o cache ainda vale (< 55 min).
3. Se as trÃªs baterem, grava o handoff numa **cÃ³pia** da sessÃ£o (`claude -p --resume --fork-session`, mesmo modelo, pela assinatura). A cÃ³pia lÃª com o cache quente e sÃ³ pode rodar o `handoff-grava.py` e ler arquivos. A sessÃ£o aberta nÃ£o Ã© tocada.
4. Cada conferÃªncia fica registrada em `~/.local/state/execucao-longa/ocioso.log` (gravou, ou por que nÃ£o gravou).

**Linha do tempo de uma sessÃ£o parada:**

| Tempo parado | O que acontece |
|---|---|
| 0 | a resposta termina e o timer de 45 min Ã© agendado |
| 3â€“12 min | se vocÃª trocou de foco, o Claude Code grava um "resumo de ausÃªncia" (`away_summary`) na conversa; isso **nÃ£o** conta como atividade |
| 45 min | handoff gravado na cÃ³pia, com o cache quente |
| ~54 min | o Claude Code compacta sozinho por ociosidade (sÃ³ acima de ~200 mil tokens), ainda com o cache quente |
| 60 min | o cache vence |
| ao voltar | se compactou: a conversa segue do resumo, barata, e o hook pede para reler o handoff junto. Se nÃ£o compactou e passou de 60 min: o hook segura a primeira mensagem uma vez (seÃ§Ã£o anterior) e mostra `/clear` + `/prime <handoff desta sessÃ£o>` |

**Por que 45 min e nÃ£o 50.** A compactaÃ§Ã£o por ociosidade vem entre 53 e 58 min, e a cÃ³pia leva 30â€“60 s mais a partida do Claude. Aos 50 min ela pode chegar depois do resumo ou passar do limite de 55 min do cache. O custo Ã© o mesmo a qualquer hora antes de 1 h (uma leitura com o cache quente); 45 deixa folga.

**A compactaÃ§Ã£o automÃ¡tica nÃ£o substitui o handoff.** O resumo perde detalhe (decisÃµes, arquivos, o que nÃ£o fazer), e ela nem sempre acontece. Em 18/10/2026, uma sessÃ£o parada com 480 mil tokens nÃ£o foi compactada, e a volta pagou a releitura cheia. O handoff aos 45 min Ã© a proteÃ§Ã£o; a compactaÃ§Ã£o Ã© bÃ´nus quando vem.

**O que jÃ¡ fez o handoff automÃ¡tico falhar** (corrigido na 1.8.5 e na 1.8.6):

- **Data do arquivo.** O Claude Code acrescenta linhas sem carimbo depois da resposta, e o hook lia isso como "a sessÃ£o andou". Agora ele decide pela Ãºltima linha com carimbo.
- **Troca de foco e `/exit`.** O `away_summary` e os comandos locais tÃªm carimbo e tambÃ©m pareciam atividade: 7 sessÃµes de 16/10 ficaram sem handoff. Agora sÃ³ contam mensagens do usuÃ¡rio e respostas do agente.
- **Handoff velho contando como recente.** Um handoff das 07:38 cobria uma resposta das 08:06, e a meia hora final se perdia. Agora sÃ³ vale o handoff gravado atÃ© 5 min antes da Ãºltima resposta. Se o cache vencer com um handoff automÃ¡tico anterior ao Ãºltimo trabalho, o aviso diz isso, em vez de "nenhum handoff".

| VariÃ¡vel | PadrÃ£o | Efeito |
|---|---|---|
| `LONGRUN_OCIOSO_MIN` | `45` | minutos parado antes de gravar (nÃ£o passe de ~45) |
| `LONGRUN_OCIOSO_TOKENS` | `200000` | contexto mÃ­nimo para gravar; `0` desliga |
| `LONGRUN_CACHE_MIN` | `55` | depois disso a cÃ³pia nÃ£o roda (o cache jÃ¡ estaria frio) |

## Use quando / nÃ£o use quando

| âœ… Use | âŒ NÃ£o use (ou quebre em sessÃµes menores) |
|---|---|
| Um objetivo, testÃ¡vel por comando | Objetivo muda no meio |
| Trabalho local e reversÃ­vel | Passos pagos/irreversÃ­veis no caminho (viram portÃ£o humano) |
| DÃ¡ para medir progresso a cada ciclo | NÃ£o hÃ¡ como verificar alÃ©m de "parece bom" |

Muitas tarefas pequenas e um backlog que cresce? Use o **modo fila** (plano Â§5.4).

## O que tem aqui

| | |
|---|---|
| [`tools/novo-longrun.sh`](tools/novo-longrun.sh) | Cria a pasta `longrun/` de uma execuÃ§Ã£o a partir dos templates |
| [`tools/loop-longrun.sh`](tools/loop-longrun.sh) | LaÃ§o headless: ciclos de `codex exec` com flock, timeout e teto de memÃ³ria; o teste decide; para por estagnaÃ§Ã£o |
| [`tools/medir-sessao.py`](tools/medir-sessao.py) | Mede uma sessÃ£o (Codex ou Claude): duraÃ§Ã£o, compactaÃ§Ãµes, tokens, cache, saÃ­da de ferramenta, curva por turno |
| [`tools/hook-longrun.sh`](tools/hook-longrun.sh) | Hook do Claude Code: faixas de contexto (50/70/85% do ponto de compactaÃ§Ã£o), handoff conferido, aviso de cache vencido, salvar antes de compactar e reler depois |
| [`tools/vigia.py`](tools/vigia.py) | Vigia (timer a cada 10 min): avisa execuÃ§Ã£o parada, parada sem aviso ou ociosa |
| [`tools/arquivar-sessoes.py`](tools/arquivar-sessoes.py) | Higiene: relatÃ³rio do espaÃ§o das sessÃµes antigas; `--aplicar` comprime, `--restaurar` devolve |
| [`tools/recall.py`](tools/recall.py) | Comando `recall`: busca em tudo o que foi dito com o Codex e o Claude (Ã­ndice SQLite FTS5, reindexado de hora em hora) |
| [`tools/faxina-claude-mem.py`](tools/faxina-claude-mem.py) | Faxina do claude-mem com backup: fila antiga, sessÃµes presas, logs |
| [`templates/`](templates/) | `goal.md` (com escala de critÃ©rios), `state/plan/progress/failures/decisions.md`, prompts `/goal` e o trecho LONG-RUN para `AGENTS.md`/`CLAUDE.md` |
| [`longrun/2026-10-01-medir-sessao/`](longrun/2026-10-01-medir-sessao/) | Exemplo real: o piloto que construiu o `medir-sessao.py` em 1 ciclo |
| [Plano](docs/PLANO-EXECUCAO-LONGA.md) | O mÃ©todo completo: critÃ©rios (Â§3.1), arquivos de estado, receitas, modo fila, guardrails, fases e liÃ§Ãµes do piloto |
| [F7 retrospectiva](docs/experimento-f7-retrospectivo-2026-10.md) | Curva de cache e custo por turno em 3 sessÃµes reais + protocolo do experimento |
| [Pesquisa julâ€“out/2026](docs/pesquisa-web-2026-10.md) | O que mudou no Codex, Claude Code e outros, com fontes |
| [Pesquisa `/goal`, contexto e fila](docs/pesquisa-goal-contexto-fila-2026-10.md) | DeterioraÃ§Ã£o de contexto, cache entre ciclos, modo fila (Symphony/Linear) |
| [Pesquisa memÃ³ria: claude-mem e banco](docs/pesquisa-memoria-claude-mem-2026-10.md) | O claude-mem funciona? Serve para os projetos? SugestÃ£o de Ã­ndice SQLite FTS5 (recall) â€” proposta F8/F9 |
| [`docs/origem/`](docs/origem/) | Material que originou o projeto |

Status: F0â€“F5 feitas; F6 pronta (nÃ£o aplicada); F7 com curva retrospectiva, experimento prospectivo pendente. F8 (recall) e F9 (faxina do claude-mem) feitas. Detalhes no Â§8 do plano.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>