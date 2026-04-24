---
description: "Guia completo dos 18 skills DevFlow — agentes, quick commands, autopilot e fluxo de trabalho"
---

# DevFlow Skills v2.0 — Guia Completo

Sistema multi-agentes para desenvolvimento de software como **pure Claude Code Skills**.
Sem CLI. Sem npm. Sem Node.js. Zero dependências.

---

## 🤖 Os 7 Agentes

| Skill | Identidade | Use quando |
|-------|-----------|-----------|
| `agents-strategist` | Product Manager | Nova feature, PRD, user stories, priorização |
| `agents-architect` | Solution Architect | Design técnico, ADRs, tech stack, database schema |
| `agents-system-designer` | System Design Specialist | Escala, infra, SLOs, capacity planning |
| `agents-builder` | Senior Developer | Implementação, refactor, debugging, code review |
| `agents-guardian` | QA & Security | Code review, OWASP audit, test strategy |
| `agents-chronicler` | Documentation Specialist | CHANGELOG, snapshots, status, docs |
| `agents-challenger` | Red Team Reviewer | Revisão adversarial pós-@guardian (críticos) |

**Bonus**: `agents-team` — orquestra múltiplos agentes via Claude Agent Teams (experimental)

---

## ⚡ Quick Commands (7)

| Skill | Uso | O que faz |
|-------|-----|-----------|
| `quick-new-feature` | `quick-new-feature autenticação JWT` | Inicia com @strategist |
| `quick-debug` | `quick-debug TypeError linha 45` | Root cause analysis |
| `quick-refactor` | `quick-refactor src/users/` | Plano @architect + execução @builder |
| `quick-security-check` | `quick-security-check src/auth/` | OWASP completo |
| `quick-system-design` | `quick-system-design Chat 1M users` | SDD com back-of-the-envelope |
| `quick-create-adr` | `quick-create-adr PostgreSQL vs MongoDB` | ADR formal com alternativas |
| `quick-codex-review` | `quick-codex-review pre-merge` | Code review adversarial |

---

## 🚀 Autopilot

Pipeline completo adaptativo — do spec ao código:

```
/autopilot docs/specs/minha-feature.md
/autopilot "Adicionar sistema de autenticação com Google OAuth"
```

Classifica a complexidade e executa apenas os agentes necessários:

| Complexidade | Pipeline |
|---|---|
| **TRIVIAL** | @builder → @guardian → @chronicler |
| **SIMPLE** | @strategist → @builder → @guardian → @chronicler |
| **MODERATE** | @strategist → @architect → @builder → @guardian → @chronicler |
| **COMPLEX** | @strategist → @architect → @system-designer → @builder → @guardian → @chronicler |

---

## 🔄 Fluxo de Trabalho Padrão

```
@strategist → @architect → @system-designer → @builder → @guardian → @chronicler
```

1. **@strategist**: Define O QUÊ fazer (PRD, stories, requisitos)
2. **@architect**: Define COMO fazer (patterns, ADRs, schema)
3. **@system-designer**: Projeta escala/produção (SDD, SLOs, infra)
4. **@builder**: FAZ acontecer (código + testes)
5. **@guardian**: Garante qualidade e segurança
6. **@chronicler**: Registra para sempre

---

## 🔀 Dois Modos de Scaling por Agente

### Parallel Subagents (padrão — 1x tokens)
Ativado automaticamente. O agente spawna workers isolados para sub-tarefas.

### Claude Agent Teams (experimental — 3-5x tokens)
Ativado com argumento `team`:
```
/agents-architect team Design de microservices para e-commerce
/agents-builder team Implementar autenticação JWT completa
/agents-guardian team Audit completo de segurança
```

**Pré-requisito:**
```json
// .claude/settings.json
{
  "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" },
  "teammateMode": "auto"
}
```
Requer Claude Code v2.1.32+

---

## 📁 Documentação Gerada

```
docs/
├── planning/
│   ├── prd-*.md              ← @strategist
│   └── stories/
│       ├── EPIC-*.md
│       └── US-*.md
├── decisions/ADR-*.md        ← @architect
├── architecture/*.md         ← @architect
├── system-design/
│   ├── sdd/                  ← @system-designer
│   ├── rfc/
│   ├── capacity/
│   └── trade-offs/
├── security/audit-*.md       ← @guardian
├── snapshots/                ← @chronicler
└── CHANGELOG.md              ← @chronicler
```

---

## 🏃 Começar Agora

```
# Nova feature — pipeline automático
/autopilot "Descreva sua feature aqui"

# Agente específico
/agents-strategist Criar PRD para sistema de notificações

# Quick command
/quick-security-check src/auth/
```
