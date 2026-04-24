---
description: "Inicia o pipeline completo para nova feature — chama @strategist para PRD e stories, depois flui naturalmente pelo pipeline"
---

# Quick: Nova Feature

Invoca o pipeline completo para a feature em `$ARGUMENTS`.

## O que fazer

1. Leia `$ARGUMENTS` como descrição da feature.
2. Se vazio, peça: "Descreva a feature em 1-2 frases."
3. Invoque imediatamente `agents-strategist`.

## Fluxo

Use Skill tool com skill="agents-strategist" e passe a descrição como tarefa.

O `@strategist` irá:
- Criar `docs/planning/stories/{feature}-story.md` com acceptance criteria mensuráveis
- Mapear escopo IN/OUT, dependências e riscos
- Classificar complexidade (TRIVIAL/SIMPLE/MODERATE/COMPLEX)
- Indicar quais agentes são necessários

Após o `@strategist` concluir, o fluxo natural continua:
`@architect` (design técnico) → `@builder` (implementação) → `@guardian` (review)

> **Dica**: Para executar o pipeline inteiro automaticamente use o skill `autopilot`.

## Exemplos de uso

```
/quick-new-feature Adicionar autenticação JWT com refresh token rotation
/quick-new-feature Exportar relatórios em PDF no painel de eventos
/quick-new-feature Sistema de notificações em tempo real para usuários
```

**Tarefa recebida:** $ARGUMENTS
