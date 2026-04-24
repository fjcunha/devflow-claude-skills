---
description: "Code review adversarial com mindset de segurança — findings ordenados por severidade (CRITICAL/HIGH/MEDIUM/LOW) com veredito APPROVE ou REQUEST_CHANGES"
---

# Quick: Codex Review

Review técnico independente do escopo em `$ARGUMENTS`.

## O que fazer

1. Leia `$ARGUMENTS` como escopo (diff atual, arquivos específicos ou "pre-merge").
2. Se vazio, use o diff atual do projeto.
3. Execute o review diretamente — não peça confirmação.

## Como executar

**Passo 1 — Identificar escopo:**
- Sem argumento / "diff": `git diff` (mudanças locais)
- Arquivos específicos: leia os arquivos listados
- "pre-merge": `git diff main...HEAD`

**Passo 2 — Analisar com mindset adversarial:**

Priorize nesta ordem:
1. **Bugs e regressions** — lógica incorreta, edge cases, race conditions
2. **Segurança** — injection, XSS, auth bypass, secrets, input não sanitizado
3. **Comportamento inesperado** — side effects, mutação de estado global
4. **Testes faltantes** — paths críticos sem cobertura, mocks que mascaram bugs
5. **Riscos arquiteturais** — acoplamento excessivo, violação de contratos

**Passo 3 — Formato obrigatório:**

```
## Code Review

### Findings (ordenados por severidade)

🔴 CRITICAL: [título]
- Arquivo: path/to/file.ts:linha
- Problema: [descrição direta]
- Fix: [como corrigir]

🟠 HIGH: [título]
- Arquivo: ...
- Problema: ...
- Fix: ...

🟡 MEDIUM: [título]
🟢 LOW: [título]

### Testes faltantes
- [path crítico sem cobertura]: [por que importa]

### Riscos residuais
- [risco aceito]: [mitigação sugerida]

### Veredito
APPROVE / REQUEST_CHANGES — [1 frase justificando]
```

Se não houver findings: "Nenhum finding encontrado. APPROVE."

## Exemplos de uso

```
/quick-codex-review
/quick-codex-review src/auth/service.ts
/quick-codex-review pre-merge
/quick-codex-review diff
```

**Escopo:** $ARGUMENTS
