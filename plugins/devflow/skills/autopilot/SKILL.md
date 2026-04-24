---
description: "Pipeline completo e adaptativo — classifica complexidade (TRIVIAL/SIMPLE/MODERATE/COMPLEX) e executa os agentes certos em sequência do spec ao código em produção"
---

# DevFlow Autopilot

Executa o pipeline completo de desenvolvimento para o spec ou tarefa em `$ARGUMENTS`.

> **Puro Claude.** Substitui `devflow autopilot` CLI com orquestração nativa via Skill tool.

---

## Fase 0 — Leitura e Classificação

**Passo 1: Leia o spec**

- `$ARGUMENTS` é um path de arquivo → leia o arquivo
- `$ARGUMENTS` é descrição inline → use diretamente
- `$ARGUMENTS` vazio → pergunte: "Qual é o spec ou tarefa?"

**Passo 2: Classifique a complexidade**

```
TRIVIAL  — Mudança isolada (1-2 arquivos), sem design novo
           Ex: corrigir bug, atualizar config, ajustar texto

SIMPLE   — Feature pequena (< 5 arquivos), lógica clara, sem arquitetura nova
           Ex: adicionar endpoint simples, criar componente básico

MODERATE — Feature com design técnico necessário, múltiplos módulos
           Ex: sistema de autenticação, integração com API externa

COMPLEX  — Sistema distribuído, infra, escala, múltiplos layers
           Ex: sistema de notificações em escala, redesign de arquitetura
```

**Passo 3: Confirme o plano**

Apresente ao usuário: complexidade detectada + justificativa + agentes que serão invocados.
Aguarde aprovação antes de iniciar.

---

## Fase 1 — Pipeline Adaptativo

### TRIVIAL → @builder → @guardian → @chronicler

**@builder**: `skill="agents-builder"`
```
Implemente: [spec]
Complexidade: TRIVIAL — sem design prévio necessário
Retorne: arquivos criados, decisões, o que @guardian deve verificar
```

**@guardian**: `skill="agents-guardian"`
```
Revise o trabalho: [output @builder]
Spec original: [spec]
Foco: code review + security check básico + testes
```

**@chronicler**: `skill="agents-chronicler"`
```
Documente: [spec + output @builder + output @guardian]
Ações: CHANGELOG + status das stories (se existirem) + sync de docs
```

---

### SIMPLE → @strategist → @builder → @guardian → @chronicler

**@strategist**: `skill="agents-strategist"`
```
Crie user story para: [spec]
Complexidade: SIMPLE — apenas story, não PRD completo
Salve em docs/planning/stories/
Retorne: path do arquivo, ACs resumidos, o que @builder precisa saber
```

**@builder** (com output @strategist): `skill="agents-builder"`
```
Implemente a story: [output @strategist]
Spec original: [spec]
Siga os ACs do @strategist. Código completo + testes (≥80% coverage).
```

**@guardian → @chronicler**: igual ao pipeline TRIVIAL

---

### MODERATE → @strategist → @architect → @builder → @guardian → @chronicler

**@strategist**: `skill="agents-strategist"`
```
Crie PRD e user stories para: [spec]
Complexidade: MODERATE — feature com design técnico necessário
Entregáveis: docs/planning/prd-{feature}.md + docs/planning/stories/US-*.md
Priorização MoSCoW
Retorne: paths, principais requisitos, constraints, o que @architect precisa saber
```

**@architect** (com output @strategist): `skill="agents-architect"`
```
Crie design técnico para: [output @strategist]
PRD: [path]  Stories: [paths]
Entregáveis: ADR-*.md + docs/architecture/{feature}.md
Retorne: ADRs criados, tech stack confirmado, schema/contratos, constraints para @builder
```

**@builder** (com outputs @strategist + @architect): `skill="agents-builder"`
```
Implemente conforme design:
Stories: [paths @strategist]
Design @architect: ADRs: [lista], tech stack: [confirmado], schema/contratos: [do @architect]
Se encontrar problema no design → PARE e reporte.
Código de produção + testes (≥80%)
```

**@guardian → @chronicler**: com todos os outputs acumulados

---

### COMPLEX → todos os 6 agentes

Igual ao MODERATE, inserindo **@system-designer** entre @architect e @builder:

**@system-designer** (com outputs @strategist + @architect): `skill="agents-system-designer"`
```
Projete o sistema em escala:
Design @architect: [outputs + paths]
NFRs do @strategist: [especialmente escala e disponibilidade]
Entregáveis obrigatórios:
  - docs/system-design/sdd/{feature}.md
  - Back-of-the-envelope: QPS, storage, bandwidth
  - SLO e reliability patterns
  - Failure modes e mitigações
Retorne: path do SDD, constraints que @builder DEVE respeitar
```

---

## Fase 2 — Tratamento de Bloqueadores

```
SE @builder reporta problema de design:
  → Retorne ao @architect com o problema específico
  → Não avance até resolução

SE @guardian reprova com issues críticos:
  → Retorne ao @builder com a lista de issues
  → Não passe ao @chronicler até aprovação

SE qualquer agente levanta questão de requisito:
  → Retorne ao @strategist para clarificação
```

---

## Fase 3 — Summary Final

```
## DevFlow Autopilot — Pipeline Concluído ✅

Spec: [spec original]
Complexidade: [TRIVIAL/SIMPLE/MODERATE/COMPLEX]
Agentes invocados: [lista]

### Artefatos Gerados
- [path]: [descrição]

### Decisões Técnicas
- [decisão]: [rationale]

### Status Final
- @guardian: [Aprovado ✅ / Pendências 🟡]
- @chronicler: [Documentado ✅]

### Próximos Passos
- [ou "Pipeline concluído — pronto para deploy"]
```

---

## Flags de Configuração

Mencione antes de iniciar para ajustar o comportamento:

| Flag | Efeito |
|------|--------|
| `--skip-strategist` | Começa direto no @architect (stories já existem) |
| `--skip-system-design` | Pula @system-designer mesmo em COMPLEX |
| `--with-challenger` | Adiciona @challenger após @guardian |
| `--team-mode` | Usa Agent Teams (requer `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) |

---

**Spec recebido:** $ARGUMENTS
