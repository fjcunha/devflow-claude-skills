# DevFlow Skills v2.0

> Sistema multi-agentes para desenvolvimento de software como **pure Claude Code Skills**.
> Sem CLI. Sem npm. Sem Node.js. Zero dependências.

[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-blue)](https://claude.ai/code)
[![Version](https://img.shields.io/badge/version-2.0.0-green)](./CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-yellow)](./LICENSE)

---

## O que é o DevFlow Skills?

DevFlow Skills é a versão **pure skills** do DevFlow — reimplementado como Claude Code plugin de marketplace. Sem CLI, sem npm install, sem Node.js.

**7 agentes especializados** + **1 autopilot** + **7 quick commands** = pipeline completo do problema ao código em produção.

```
@strategist → @architect → @system-designer → @builder → @guardian → @chronicler
```

---

## Estrutura do Marketplace

```
devflow-skills/
├── .claude-plugin/
│   └── marketplace.json          ← Catálogo do marketplace
├── plugins/
│   └── devflow/
│       ├── .claude-plugin/
│       │   └── plugin.json       ← Manifesto do plugin
│       └── skills/
│           ├── agents-strategist/SKILL.md
│           ├── agents-architect/SKILL.md
│           ├── agents-system-designer/SKILL.md
│           ├── agents-builder/SKILL.md
│           ├── agents-guardian/SKILL.md
│           ├── agents-chronicler/SKILL.md
│           ├── agents-challenger/SKILL.md
│           ├── agents-team/SKILL.md
│           ├── quick-debug/SKILL.md
│           ├── quick-new-feature/SKILL.md
│           ├── quick-system-design/SKILL.md
│           ├── quick-security-check/SKILL.md
│           ├── quick-refactor/SKILL.md
│           ├── quick-create-adr/SKILL.md
│           ├── quick-codex-review/SKILL.md
│           ├── autopilot/SKILL.md
│           ├── devflow-help/SKILL.md
│           └── devflow-status/SKILL.md
└── docs/
    ├── templates/
    │   └── adr-000-template.md
    └── standards/
        └── status-consolidation-guide.md
```

---

## Skills Disponíveis (18 total)

### Agentes (8)

| Skill | Descrição |
|-------|-----------|
| `agents-strategist` | Product Manager — PRDs, stories, priorização |
| `agents-architect` | Solution Architect — ADRs, schema, API contracts |
| `agents-system-designer` | System Design — escala, infra, SLOs, capacity |
| `agents-builder` | Senior Dev — implementação, refactor, debug |
| `agents-guardian` | QA & Security — code review, OWASP, testes |
| `agents-chronicler` | Docs & Memory — CHANGELOG, snapshots, status |
| `agents-challenger` | Red Team — revisão adversarial pós-guardian |
| `agents-team` | Team Lead — orquestração via Agent Teams |

### Quick Commands (7)

| Skill | Quando usar |
|-------|------------|
| `quick-new-feature` | Nova feature — inicia pipeline com @strategist |
| `quick-debug` | Bug — root cause analysis estruturado |
| `quick-refactor` | Refatoração segura com plano |
| `quick-security-check` | Auditoria OWASP completa |
| `quick-system-design` | SDD com back-of-the-envelope |
| `quick-create-adr` | ADR formal com alternativas |
| `quick-codex-review` | Code review adversarial pre-merge |

### Orchestration (3)

| Skill | Descrição |
|-------|-----------|
| `autopilot` | Pipeline adaptativo completo ⭐ |
| `devflow-help` | Guia de uso |
| `devflow-status` | Status atual do projeto |

---

## Instalação

### Via Claude Code Marketplace

```bash
# Validar o plugin
/plugin validate .

# Instalar no projeto
/plugin install devflow-marketplace
```

### Via git (manual)

```bash
# Clone o repositório
git clone https://github.com/evolve-labs-cloud/devflow-skills.git

# Instale o plugin a partir do caminho local
/plugin install ./devflow-skills
```

---

## Uso

### Pipeline Automático

```
/autopilot docs/specs/minha-feature.md
/autopilot "Adicionar autenticação com Google OAuth"
```

Complexidade detectada automaticamente:
- **TRIVIAL** → @builder → @guardian → @chronicler
- **SIMPLE** → @strategist → @builder → @guardian → @chronicler
- **MODERATE** → @strategist → @architect → @builder → @guardian → @chronicler
- **COMPLEX** → todos os 6 agentes em sequência

### Agentes Individuais

```
/agents-strategist Criar PRD para sistema de notificações
/agents-architect Design de autenticação JWT
/agents-builder Implementar story US-001
/agents-guardian Revisar segurança do módulo de pagamentos
```

### Quick Commands

```
/quick-new-feature Sistema de relatórios em PDF
/quick-debug TypeError: Cannot read property 'id' of undefined
/quick-security-check src/auth/
/quick-system-design Chat system para 500k usuários
```

---

## Arquitetura dos Agentes

Cada agente possui:
- **Hard Stops** — o que NUNCA deve fazer (enforced via prompt)
- **Mandatory Delegation** — quando invocar outros agentes via Skill tool
- **Exit Checklist** — verificação bloqueante antes de finalizar
- **Scaling** — Parallel Subagents (padrão) ou Agent Teams (experimental)

---

## Modo Team (Experimental)

Para colaboração peer-to-peer entre agentes:

```json
// .claude/settings.json
{
  "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" },
  "teammateMode": "auto"
}
```

Requer Claude Code v2.1.32+. Custo: 3-5x tokens.

```
/agents-architect team Design de microservices para e-commerce
/agents-builder team Implementar autenticação JWT completa
```

---

## Migração do DevFlow v1.x

```bash
# Antes (v1.x — npm)
npm install -g @evolve.labs/devflow
devflow init && devflow autopilot docs/specs/feature.md

# Agora (v2.0 — pure skills)
/plugin install devflow-marketplace
/autopilot docs/specs/feature.md
```

---

## Licença

MIT © Evolve Labs
