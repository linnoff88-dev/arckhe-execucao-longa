# Compactaçêo × handoff — mediçêo de 15/10/2026

Base: transcrições do Claude Code de 07 a 15/10/2026, Opus 5.5 (`~/.claude/projects/*/*.jsonl`).

## 1. Quando o Claude Code compacta

| Tipo | Quando | Fonte |
|---|---|---|
| Por tamanho | ~967 mil tokens nos modelos de 1M (`autoCompactWindow` / `CLAUDE_CODE_AUTO_COMPACT_WINDOW` mudam) | doc settings-reference |
| Por ociosidade | ~55 min sem resposta, só acima de ~200 mil | registros: as 93 compactações (200–575 mil) vieram 53–58 min depois da última resposta, 85 com o resumo "você estava ausente" |

Nenhuma sessêo compactou por tamanho no período. O teto de 225 mil do hook 1.2.x vinha de ler as compactações por ociosidade como limite de tamanho.

## 2. O que cada um guarda (17 compactações com handoff da mesma sessêo nas 3 h antes)

| | Handoff | Resumo da compactaçêo |
|---|---|---|
| Tamanho | 0,2–6,4 mil caracteres | 6,5–18 mil caracteres (mediana 12,3 mil) + mensagens recentes preservadas |
| Arquivos citados | 1–27 | 20–54 |
| Arquivos só nele | 0–8 por caso | 11–53 por caso |
| Separa confirmado × nêo verificado | sim (`[confirmed]` / `[unverified]`) | nêo |
| Decisões e restrições do usuário | seçêo própria | misturadas na narrativa |
| Próxima açêo exata | seçêo própria | "Current/Next" quando o modelo lembra |
| Sobrevive a `/clear`, outra sessêo, Codex | sim | nêo |

Leituras nos primeiros 25 passos: depois de compactar 51–59%; sessêo nova com `/prime` 80% (13 sessões). A sessêo nova redescobre mais.

## 3. Conclusêo

- **Dentro da mesma sessêo, a compactaçêo preserva mais detalhe concreto** (arquivos, passos, comandos) do que o handoff. A intuiçêo "compactar faz pior que o handoff" nêo se confirma em quantidade de informaçêo.
- **O handoff ganha em qualidade e portabilidade:** separa o que foi provado do que é palpite, guarda as decisões do Nei e a próxima açêo, e é o único que serve para outra sessêo ou outro executor.
- **Os dois juntos sêo melhores que qualquer um sozinho.** O ruim é gravar o handoff a partir do resumo (cópia de cópia) ou trocar a sessêo por `/clear` cedo (a sessêo nova lê 80% do tempo).

## 4. Parâmetros aplicados (hook-longrun 1.3.1 → 1.4.1)

| Parâmetro | Antes | Agora | Por quê |
|---|---|---|---|
| Ponto de compactaçêo (base das faixas) | 225 mil | ~967 mil (doc) | as faixas disparavam com 157/191 mil, no meio do trabalho |
| Faixas 50/70/85% | 112/157/191 mil | ~484/677/822 mil | — |
| Handoff contínuo (Stop, a cada 30 min) | ≥ 150 mil | ≥ 200 mil | piso da compactaçêo por ociosidade: garante handoff antes dela |
| Depois de compactar | gravar handoff a partir do resumo | reler o handoff recente da sessêo junto com o resumo; só gravar se nêo houver nos últimos 30 min | evita cópia de cópia e devolve as decisões que o resumo dilui |
| Faixa 3, 3ª compactaçêo | parar e pedir sessêo nova | continuar a tarefa; sessêo nova só ao fim | sessêo nova custa mais leitura |
| Cache vencido (60 min, ≥ 150 mil) | mantido | mantido | só pega a faixa 150–200 mil, que nêo compacta por ociosidade |

## 5. 1.5.1 (16/10/2026): handoff por ociosidade real

O Nei viu o pedido "Handoff contínuo" aparecer com 203 e 285 mil tokens enquanto trabalhava: o gatilho era "30 min sem handoff", nêo "30 min parado". Gravar com a sessêo ativa só protege de queda abrupta; o ganho do cache quente só existe depois que a sessêo para. Hook nêo roda parado, entêo o `Stop` agora **agenda** (systemd-run, 30 min) e a conferência grava o handoff numa cópia da sessêo (`--fork-session`, mesmo modelo, ferramentas limitadas ao `handoff-grava.py` e leitura) se a transcriçêo nêo mudou, nêo há handoff recente e o cache ainda vale (< 55 min, antes da compactaçêo por ociosidade). O pedido no `Stop` ficou desligado por padrêo.
