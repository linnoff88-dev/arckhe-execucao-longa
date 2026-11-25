/goal
RESULTADO: <resultado final em uma frase>

VERIFICAÇêO (só termina quando todos passarem):
- <comando> → <saída esperada>

RESTRIÇÕES: <o que nêo pode>. Uso só pela assinatura; nenhuma API sem autorizaçêo.

ESTADO: use longrun/<pasta>/ (goal.md, plan.md, state.md, progress.md, failures.md, decisions.md, canal.md).
Após qualquer compactaçêo ou retomada, releia goal.md, state.md, plan.md e canal.md antes de agir. Registre no canal.md (só acrescentar) fatos, aprendizados, glossário e armadilhas assim que surgirem.

CICLO: analisar → escolher a próxima açêo útil → executar → testar → observar → corrigir → atualizar state/progress → commit no checkpoint → continuar.
Enquanto existir uma próxima açêo objetiva, segura e alinhada ao objetivo, execute-a sem esperar nova instruçêo.
3 ciclos sem avanço mensurável = parar, registrar em failures.md e me chamar.

PARE E ME CHAME SÓ SE: gasto de crédito/API, açêo irreversível ou externa (push em produçêo, e-mail, apagar), credencial ausente, decisêo de negócio, conflito real entre requisitos.
