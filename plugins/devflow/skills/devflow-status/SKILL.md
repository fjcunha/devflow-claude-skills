---
description: "Gera relatório do estado atual do projeto: ADRs, stories, features ativas, últimas mudanças e status de qualidade"
---

# DevFlow Status

Analisa e reporta o estado atual do projeto.

## O que fazer

Leia os arquivos abaixo e gere o relatório no formato especificado:

### 1. Snapshots Recentes
- Ler `docs/snapshots/` — mostrar último snapshot (data, features)
- Se não existir: indicar "nenhum snapshot criado ainda"

### 2. Decisões Arquiteturais (ADRs)
- Listar `docs/decisions/` — ADRs aceitos vs propostos vs deprecated
- Contar total por status

### 3. User Stories & Epics
- Verificar `docs/planning/stories/`
- Contar por status: Draft | In Progress | Completed ✅
- Calcular progresso (X/Y stories completas)

### 4. Estado do Projeto
- Ler `.devflow/project.yaml` (se existir)
- Mostrar versão, features ativas, status, fase

### 5. Últimas Mudanças
- Ler `docs/CHANGELOG.md` — últimas 3 entradas

### 6. Security & Quality
- Verificar `docs/security/` — audits recentes
- Stories com QA Approved ✅ vs pendentes

---

## Formato do Output

```
📊 DevFlow Status Report
========================

Versão: [versão ou "não configurado"]
Último Snapshot: [data + resumo ou "nenhum snapshot ainda"]

✅ Decisões Arquiteturais (ADRs)
   Accepted: X | Proposed: Y | Total: Z
   - ADR-001: [título] (Accepted ✅)
   - ADR-002: [título] (Proposed)

📋 User Stories
   Completed: X | In Progress: Y | Draft: Z
   Progress: X/total (XX%)

🎯 Features Ativas
   - [lista do .devflow/project.yaml ou "não configurado"]

🔐 Security
   - Último audit: [data ou "nenhum"]
   - Issues críticos pendentes: [X ou "nenhum"]

📝 Últimas Mudanças (CHANGELOG)
   - [entrada mais recente]
   - [segunda entrada]
   - [terceira entrada]

🔗 Estado Geral
   [síntese em 1-2 linhas do estado atual do projeto]
```

Gere este relatório agora lendo os arquivos do projeto.
