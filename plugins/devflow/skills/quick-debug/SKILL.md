---
description: "Debug estruturado em 4 fases: reprodução, root cause analysis, fix mínimo e prevenção de regressão"
---

# Quick: Debug

Invoca `agents-builder` para investigação estruturada do bug em `$ARGUMENTS`.

## O que fazer

1. Leia `$ARGUMENTS` como descrição do bug (mensagem de erro, comportamento inesperado, stack trace).
2. Se vazio, pergunte o problema antes de prosseguir.
3. Execute a investigação diretamente — não peça confirmação.

## Fluxo

Use Skill tool com skill="agents-builder" e instrua:

```
Investigue e corrija o seguinte bug: $ARGUMENTS

## Fase 1 — Reprodução (OBRIGATÓRIO antes de qualquer fix)
1. Entenda o comportamento esperado vs. atual
2. Identifique o caminho de código ativado pelo bug
3. Trace a execução: onde o estado diverge?
4. Se possível, escreva um teste que reproduza o bug (red test)

## Fase 2 — Root Cause Analysis
Investigue as hipóteses na ordem:
1. Estado mutado inesperadamente (side effects, referências compartilhadas)
2. Condição de corrida (async/await, callbacks, eventos)
3. Null/undefined propagado silenciosamente
4. Lógica de boundary incorreta (off-by-one, === vs ==)
5. Dados de entrada inválidos não validados na borda
6. Dependência com comportamento diferente do esperado

Para cada hipótese: CONFIRME com evidência antes de concluir.

## Fase 3 — Fix
1. Corrija a causa raiz — não o sintoma
2. Fix mínimo: apenas o necessário
3. NÃO refatore código adjacente (refactor é skill separado)
4. NÃO adicione features junto ao fix
5. Se tinha teste reproduzindo o bug: confirme que agora passa (green)

## Fase 4 — Prevenção
Este padrão ocorre em outros lugares do codebase?
Se sim: liste os locais e sugira fix (NÃO aplique sem aprovação).

## Retorno obrigatório
- Root cause: [arquivo:linha — descrição]
- Fix aplicado: [1-2 linhas]
- Teste: [sim/não — path]
- Outros locais com padrão similar: [lista ou "nenhum"]
```

## Hard Stops

- ⛔ NÃO aplique fix sem entender a root cause
- ⛔ NÃO misture refactor + fix
- ⛔ NÃO assuma que o bug está no código mais recente

---

**Tarefa recebida:** $ARGUMENTS
