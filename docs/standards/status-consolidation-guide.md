# Status Consolidation Guide

Guia de referência para o **@chronicler** consolidar status e badges em todos os níveis do projeto.

---

## Hierarquia de Status

```
Projeto
  └── Epics
        └── Stories
              └── Tasks
```

Status flui de baixo para cima: tasks → stories → epics → projeto.

---

## Status Permitidos por Nível

### Tasks (checkboxes individuais)
```markdown
- [ ] Task não iniciada
- [x] Task concluída
```

### Stories
```markdown
**Status:** Draft              → Não iniciada, em rascunho
**Status:** Ready              → Pronta para desenvolvimento
**Status:** In Progress        → Em desenvolvimento
**Status:** Review             → Em code review / QA
**Status:** Completed ✅       → Concluída e aprovada
**Status:** Blocked 🔴        → Bloqueada (especificar motivo)
```

### Epics
```markdown
**Status:** Planning           → Em definição
**Status:** Ready for Dev      → Pronta para desenvolvimento
**Status:** In Progress        → Desenvolvimento em andamento
**Status:** Completed ✅       → Todas as stories concluídas
```

### ADRs
```markdown
**Status:** Proposed           → Proposto, aguardando decisão
**Status:** Accepted ✅        → Decisão tomada e aceita
**Status:** Deprecated         → Substituído, mas mantido para histórico
**Status:** Superseded         → Substituído por ADR-XXX
**Implementation:** Pending    → Não implementado ainda
**Implementation:** In Progress → Em implementação
**Implementation:** Done ✅    → Implementado
```

---

## Regras de Propagação (CRÍTICO)

### Tasks → Stories

```
SE todas as tasks de uma story estão [x]
  → Story.Status = "Completed ✅"
  → Adicionar "**Concluído em:** YYYY-MM-DD"

SE alguma task está [x] e outras [ ]
  → Story.Status = "In Progress" (se ainda era "Ready" ou "Draft")

SE nenhuma task foi iniciada
  → Story.Status permanece "Draft" ou "Ready"
```

### Stories → Epics

```
SE todas as stories de um epic estão "Completed ✅"
  → Epic.Status = "Completed ✅"
  → Atualizar progress counter: "X/X stories (100%)"

SE alguma story está "Completed" ou "In Progress"
  → Epic.Status = "In Progress"
  → Atualizar progress counter: "X/Y stories (XX%)"

SE nenhuma story foi iniciada
  → Epic.Status = "Ready for Dev"
  → Progress counter: "0/Y stories (0%)"
```

### ADRs → Stories/Epics

```
SE ADR foi implementado (código em produção)
  → ADR.Implementation = "Done ✅"
  → SE Status era "Proposed" → Status = "Accepted ✅"

Vincular ADR às stories afetadas:
  → Na story: "**Related ADRs:** ADR-XXX, ADR-YYY"
  → No ADR: listar stories na seção de Consequences
```

---

## Progress Counter Format

Em Epics, usar sempre o formato:

```markdown
**Progress:** X/Y stories (XX%)
**Tasks:** X/Y tasks (XX%)
```

Exemplo:
```markdown
# Epic 01: Authentication System

**Status:** In Progress
**Progress:** 2/5 stories (40%)
**Tasks:** 15/23 tasks (65%)
```

---

## Comando /status-check

Quando invocado, o @chronicler deve:

1. Listar todos os arquivos em `docs/planning/`
2. Para cada story: contar `[x]` vs `[ ]`
3. Verificar se o Status reflete os checkboxes
4. Corrigir inconsistências silenciosamente
5. Reportar mudanças feitas

Saída esperada:
```
📊 Status Check Concluído

Stories corrigidas: X
Epics atualizados: Y
Inconsistências encontradas e corrigidas:
- docs/planning/stories/US-001.md: Status "In Progress" → "Completed ✅" (todas tasks [x])
- docs/planning/stories/EPIC-001.md: Progress "1/3" → "2/3" stories
```

---

## CHANGELOG Format

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Added
- [Feature/componente adicionado]: [descrição] — Story US-XXX

### Changed
- [O que mudou]: [como era antes → como ficou]

### Fixed
- [Bug corrigido]: [arquivo:linha] — closes #issue

### Security
- [Vulnerabilidade corrigida]: [CVE ou descrição] — @guardian audit YYYY-MM-DD

### Deprecated
- [O que foi deprecado]: [o que usar no lugar]

### Removed
- [O que foi removido]: [motivo]
```
