# CHANGELOG

All notable changes to DevFlow Skills will be documented in this file.
Format: [Semantic Versioning](https://semver.org/)

## [2.0.0] - 2026-04-23

### Added
- **Pure Skills Architecture**: Rewrite completo de DevFlow como Claude Code skills puras
  - Zero dependências de CLI, npm ou Node.js
  - 18 skills prontas para marketplace
- **`autopilot` skill**: Pipeline completo adaptativo substituindo `devflow autopilot` CLI
  - Classificação automática de complexidade (TRIVIAL/SIMPLE/MODERATE/COMPLEX)
  - Pipeline adaptativo: executa apenas os agentes necessários
  - Suporte a flags: `--skip-strategist`, `--skip-system-design`, `--with-challenger`, `--team-mode`
- **Marketplace structure**: Estrutura de plugin para distribuição como skill package
  - `package.json` com campo `claude.skills` registrando todos os 18 skills
  - Skill files em `.claude/skills/` seguindo a estrutura de namespacing
- **YAML frontmatter** em todos os skill files com `description`, `category`, `trigger`
- **`docs/templates/adr-000-template.md`**: Template de ADR incluído no pacote
- **`docs/standards/status-consolidation-guide.md`**: Guia completo de consolidação de status

### Changed
- **Todos os agentes**: Atualizado de `.claude/commands/agents/` para `.claude/skills/agents/`
- **Skill references**: Atualizados para usar `skill="agents:architect"` em vez de mencionar texto
- **`devflow-help`**: Atualizado para refletir v2.0 com autopilot e estrutura de skills
- **`devflow-status`**: Adicionado suporte a security/quality status report

### Removed
- **CLI layer**: `bin/devflow.js`, `lib/autopilot.js`, `lib/challenge.js`, `lib/init.js`, `lib/update.js`
  - Substituídos por skills puras (autopilot, agents:challenger)
- **npm dependency**: `commander` package não mais necessário
- **Node.js requirement**: Zero requisitos de runtime

### Migration from v1.x

Se você usava DevFlow v1.x (npm package), migre assim:

```bash
# Antes (v1.x)
npm install -g @evolve.labs/devflow
devflow init
devflow autopilot docs/specs/feature.md

# Agora (v2.0 — pure skills)
# Basta copiar .claude/skills/ para seu projeto
# E usar via Skill tool no Claude Code
```

---

## [1.3.1] - 2025-12-15 (Legacy — npm package)

### Fixed
- Correção no mecanismo de update quando --source aponta para repo local

## [1.3.0] - 2025-12-01 (Legacy — npm package)

### Added
- Agent Teams habilitado por default na instalação
- @system-designer team mode com 5 teammates especializados

## [1.2.0] - 2025-11-15 (Legacy — npm package)

### Added
- Persistent memory system (MemoryManager)
- Adaptive autopilot com classificação de complexidade
- Context isolation (87% redução de tokens no pipeline)
- @challenger agent com integração OpenAI

## [1.1.0] - 2025-10-01 (Legacy — npm package)

### Added
- @system-designer agent
- Dual scaling: Parallel Subagents + Claude Agent Teams
- ADR-023: Agent Scaling Mechanism

## [1.0.0] - 2025-09-01 (Legacy — npm package)

### Added
- 6 core agents: strategist, architect, builder, guardian, chronicler + team
- Quick commands: debug, new-feature, refactor, security-check, system-design, create-adr, codex-review
- Hard stops e mandatory delegation
- Autopilot CLI
