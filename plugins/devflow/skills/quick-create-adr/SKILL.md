---
description: "Cria Architecture Decision Record formal com contexto, decisão, alternativas consideradas e consequências"
---

# Quick: Criar ADR

Cria um ADR formal para a decisão em `$ARGUMENTS`.

## O que fazer

1. Leia `$ARGUMENTS` como a decisão técnica a documentar.
2. Se vazio, peça: "Qual decisão técnica você quer documentar?"
3. Invoque imediatamente `agents-architect`.

## Instruções para o @architect

Use Skill tool com skill="agents-architect" e instrua:

```
Crie um ADR formal para a seguinte decisão: $ARGUMENTS

Antes de criar:
- Liste ADRs existentes em docs/decisions/ para escolher o próximo número sequencial
- Leia docs/decisions/000-template.md ou docs/templates/adr-000-template.md se existir

O ADR DEVE conter:
- Status: Proposed | Accepted | Deprecated
- Contexto: problema que motivou a decisão e constraints existentes
- Decisão: o que foi decidido, em linguagem direta e afirmativa
- Alternativas consideradas: pelo menos 2 opções com prós, contras e por que não foram escolhidas
- Consequências: benefícios esperados, trade-offs aceitos, riscos e mitigações
- Notas de implementação: orientações para @builder executar

Salve em docs/decisions/ADR-{NNN}-{titulo-kebab-case}.md

Após criar:
- Atualize Status para "Accepted" se a decisão já foi tomada
- Adicione Decision Date e Decided by
```

## Exemplos de uso

```
/quick-create-adr Usar PostgreSQL ao invés de MongoDB para persistência principal
/quick-create-adr Adotar JWT com refresh token rotation para autenticação
/quick-create-adr Migrar de REST para GraphQL no gateway público
/quick-create-adr Usar Redis para rate limiting distribuído
```

**Decisão:** $ARGUMENTS
