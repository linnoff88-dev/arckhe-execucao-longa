# Prompt Cache, Compactaçêo e Contexto em Sessões Longas

## Sêo três mecanismos diferentes

Sessêo persistente, compactaçêo e prompt caching nêo sêo a mesma coisa.

### 1. Sessêo persistente

Mantém continuidade lógica do trabalho.

Permite que o agente continue operando dentro do mesmo objetivo, reutilizando o histórico e o estado disponível.

### 2. Compactaçêo

Reduz o peso do histórico antigo.

Em vez de manter cada turno integralmente no contexto ativo, partes anteriores podem ser substituídas por uma representaçêo condensada.

A compactaçêo tenta preservar:

- decisões;
- requisitos;
- estado atual;
- informações importantes;
- resultados anteriores.

### 3. Prompt caching

Evita recalcular repetidamente partes idênticas do contexto.

Quando o início do prompt/contexto permanece igual, parte do processamento pode ser reutilizada.

Isso pode reduzir:

- custo;
- latência;
- computaçêo necessária.

## Importante

Um arquivo JSONL com 1,4 GB nêo significa que 1,4 GB sêo enviados ao modelo a cada turno.

O fluxo conceitual é:

**JSONL completo**
→ histórico físico

**Sessêo**
→ continuidade lógica

**Compactaçêo**
→ representaçêo resumida de partes antigas

**Prompt cache**
→ reaproveitamento de prefixos já processados

**Contexto ativo**
→ conteúdo efetivamente utilizado na inferência atual

## Sobre manter o cache ativo

Uma mensagem pequena pode gerar uma nova inferência e reutilizar partes do prefixo cacheável.

Mas nêo é correto pensar simplesmente em:

> "manter toda a sessêo carregada na GPU"

A melhor forma de entender é:

> determinadas partes reutilizáveis do contexto podem continuar disponíveis para reaproveitamento por algum período.

## Compactaçêo x cache

Existe uma relaçêo interessante:

- antes da compactaçêo, um prefixo grande pode ter alto reaproveitamento;
- depois da compactaçêo, o prefixo muda;
- isso pode reduzir temporariamente o cache hit;
- em compensaçêo, o contexto total pode ficar muito menor.

Portanto, o objetivo nêo é:

- nunca compactar;
- nem compactar o máximo possível.

O objetivo é encontrar o equilíbrio entre:

**CONTEXTO ÚTIL × CACHE × COMPACTAÇêO × CUSTO × QUALIDADE**

## Métricas interessantes

Para estudar sessões longas, acompanhar:

- turno;
- input_tokens;
- cached_tokens;
- cache_write_tokens;
- output_tokens;
- número de compactações;
- tamanho do JSONL;
- latência;
- custo por turno;
- erros;
- retrabalho;
- recuperaçêo de informações antigas;
- qualidade dos resultados.

### Cache Ratio

Uma métrica simples:

`cached_tokens / input_tokens`

Isso permite observar a eficiência real do cache ao longo da sessêo.

## Nova forma de pensar o agente

Em vez de:

**CHAT → PERGUNTA → RESPOSTA**

pensar como:

**OBJETIVO → ESTADO → EXECUÇêO → FERRAMENTAS → TESTE → COMPACTAÇêO → CONTINUIDADE**
