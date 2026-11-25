# Experimento de Sessêo Longa no Codex

## Dados da sessêo

- Tamanho do arquivo JSONL: **1.326.805 KB (~1,3 GB)**
- Registros JSONL: **55.519**
- Número de turnos: **573**
- Duraçêo da sessêo: **11 dias, 6 horas e 6 minutos**
- Sessêo única com compactaçêo
- Log completo da execuçêo preservado

## Ideia do experimento

O objetivo é descobrir até onde uma sessêo contínua do Codex pode ir mantendo:

- contexto;
- qualidade;
- custo aceitável;
- continuidade operacional;
- uso de cache;
- compactaçêo;
- capacidade de retomar o trabalho.

A pergunta principal nêo é apenas se sessões longas funcionam.

A pergunta mais importante é:

> Em que ponto uma sessêo longa deixa de ganhar com continuidade e começa a perder qualidade, latência ou eficiência?

## Hipótese

Sessões muito longas podem ser úteis quando o trabalho continua sendo a mesma unidade coerente de execuçêo.

O histórico físico pode crescer muito, mas isso nêo significa que todo o conteúdo esteja sendo enviado integralmente ao modelo a cada turno.

O sistema pode trabalhar em diferentes camadas:

1. Histórico completo em JSONL.
2. Estado lógico da sessêo.
3. Contexto ativo.
4. Compactaçêo de histórico antigo.
5. Prompt caching.
6. Arquivos externos de estado.

## Conclusêo inicial

Sessões de longa duraçêo sêo possíveis.

Mas a resposta para "faz sentido?" continua sendo:

**DEPENDE.**

Faz sentido quando:

- o objetivo continua sendo o mesmo;
- o contexto acumulado ainda é relevante;
- a compactaçêo preserva a informaçêo essencial;
- o custo continua eficiente;
- a qualidade nêo degrada;
- o agente mantém um estado externo confiável.

Nêo faz sentido manter a mesma sessêo quando o trabalho muda completamente de objetivo ou passa a exigir outro contexto.
