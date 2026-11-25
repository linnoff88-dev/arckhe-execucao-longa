# Instruçêo para Execuçêo Longa no Codex

Use este modelo no início de uma tarefa longa.

```text
/goal

OBJETIVO:
[descreva exatamente o resultado final]

Trabalhe de forma contínua até atingir esse objetivo.

REGRAS:
- nêo pare ao terminar uma etapa;
- sempre escolha a próxima açêo útil;
- execute, teste, observe, corrija e continue;
- mantenha o estado importante em arquivos;
- nêo dependa apenas da memória da conversa;
- atualize o progresso durante a execuçêo;
- após compactaçêo, releia os arquivos de estado;
- só peça minha intervençêo se houver bloqueio real, credencial ausente, risco destrutivo ou decisêo de negócio;
- para decisões técnicas reversíveis e seguras, decida e continue;
- valide o resultado na prática, nêo apenas pelo código.

Use estes arquivos:

goal.md
- objetivo final
- critérios de sucesso

plan.md
- plano atual
- próximos passos

state.md
- estado atual do projeto
- o que já funciona
- o que falta

progress.md
- etapas concluídas
- checkpoints

failures.md
- erros encontrados
- tentativas
- soluções

decisions.md
- decisões importantes
- motivos

CICLO DE TRABALHO:

ANALISAR
→ ESCOLHER PRÓXIMA AÇêO
→ EXECUTAR
→ TESTAR
→ OBSERVAR
→ CORRIGIR
→ ATUALIZAR ESTADO
→ CONTINUAR

CONDIÇêO DE PARADA:

Nêo encerre porque trabalhou muito ou terminou uma etapa.

Encerre somente quando:
1. o objetivo estiver concluído;
2. os critérios de sucesso estiverem validados;
3. nêo houver pendências relevantes;
4. ou existir um bloqueio real que dependa de mim.
```

## Regra principal

> Enquanto existir uma próxima açêo objetiva, segura e alinhada ao objetivo, execute-a e continue sem esperar nova instruçêo.

## Por que isso funciona melhor

Nêo instrua:

> "trabalhe por 10 horas"

Prefira:

> "continue trabalhando até que esta condiçêo verificável seja atingida"

Agentes trabalham melhor quando possuem:

- objetivo claro;
- condiçêo de sucesso;
- autonomia delimitada;
- critérios de parada;
- estado persistente;
- ciclo de validaçêo.
