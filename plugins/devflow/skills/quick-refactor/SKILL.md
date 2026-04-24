---
description: "Refatoração segura em 2 etapas: @architect planeja (sem implementar), @builder executa seguindo o plano"
---

# Quick: Refactor

Refatoração segura do escopo em `$ARGUMENTS` via `@architect` + `@builder`.

## O que fazer

1. Leia `$ARGUMENTS` como escopo (arquivo, módulo, padrão ou objetivo).
2. Se vazio, pergunte o escopo antes de prosseguir.
3. Execute o fluxo architect → builder sem pedir confirmação adicional.

## Passo 1 — @architect planeja

Use Skill tool com skill="agents-architect" e instrua:

```
Analise o escopo de refactor: $ARGUMENTS

1. Leia os arquivos em escopo — entenda o código atual
2. Identifique problemas: duplicação, acoplamento, violações SOLID, naming, complexidade
3. Proponha o plano: quais mudanças, em que ordem, risco de cada uma (ALTO/MÉDIO/BAIXO)
4. Documente como ADR APENAS se a mudança afetar arquitetura
   (ex: extrair módulo, mudar padrão global)
5. NÃO implemente — apenas planeje e documente

Critérios de um bom refactor:
- Comportamento externo INALTERADO (testes passam antes e depois)
- Cada mudança atômica e reversível
- Nomeação consistente com o restante do projeto
- Zero novos TODOs ou tech debt

Retorne: lista de mudanças priorizadas com justificativa e risco.
```

## Passo 2 — @builder implementa

Use Skill tool com skill="agents-builder" e instrua:

```
Implemente o refactor planejado pelo @architect: $ARGUMENTS

Regras obrigatórias:
1. Siga o plano do @architect — não invente mudanças extras
2. Uma mudança por vez — commit atômico por mudança significativa
3. NÃO altere comportamento externo — apenas estrutura interna
4. NÃO adicione features, logs ou comentários além do necessário
5. NÃO refatore código fora do escopo definido

Ao finalizar:
- Confirme que os testes passam (se existirem)
- Retorne lista de arquivos modificados com descrição
```

## Hard Stops

- ⛔ NÃO refatore + adicione feature no mesmo PR
- ⛔ NÃO mude comportamento observável (APIs públicas, contratos)
- ⛔ NÃO pule @architect para refactors de escopo médio/grande

---

**Tarefa recebida:** $ARGUMENTS
