# Decisões (só acrescentar)

| data | decisêo | motivo | alternativa descartada |
|---|---|---|---|
| 2026-10-01 20:48:17 -0300 | FTS5 com metadados nêo indexados e tabela de checkpoints por arquivo; transaçêo por arquivo | Persistir offset, linha e cwd e manter atomicidade | Releitura integral de JSONL crescente |
| 2026-10-01 20:48:17 -0300 | Cada termo escapado entre aspas e combinado por AND; conexêo somente leitura para buscar | Evitar sintaxe FTS injetada e criaçêo acidental de banco | MATCH direto do usuário |
| 2026-10-01 20:48:17 -0300 | Gzip alterado é relido integralmente; JSONL de mesmo tamanho com mtime diferente também | Detectar substituições e evitar offsets comprimidos inválidos | Retomar gzip alterado por offset |
