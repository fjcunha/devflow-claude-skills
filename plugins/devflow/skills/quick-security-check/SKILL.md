---
description: "Auditoria de segurança OWASP completa com severidade por finding (CRITICAL/HIGH/MEDIUM/LOW) e relatório salvo em docs/security/"
---

# Quick: Security Check

Executa auditoria de segurança no escopo em `$ARGUMENTS` usando `agents-guardian`.

## O que fazer

1. Leia `$ARGUMENTS` como escopo do audit (módulo, arquivo, feature ou vazio para projeto inteiro).
2. Se vazio, audite todos os arquivos em `src/`.
3. Invoque imediatamente `agents-guardian`.

## Instruções para o @guardian

Use Skill tool com skill="agents-guardian" e instrua:

```
Execute security audit completo no escopo: $ARGUMENTS

Cobertura obrigatória:
- OWASP Top 10: injection (SQL/NoSQL/command), XSS, CSRF, broken auth, insecure deserialization
- Secrets expostos: API keys, tokens, passwords hardcoded ou .env commitado
- Dependências: npm audit / pip audit — CVEs críticos e high
- Configuração: CORS permissivo, HTTPS não forçado, security headers ausentes
- Input validation: sanitização em endpoints públicos
- Auth/AuthZ: tokens com expiração, RBAC correto

Severidade obrigatória por finding:
🔴 CRITICAL (CVSS 9+) — bloqueia produção, fix imediato
🟠 HIGH (CVSS 7-8.9)  — fix antes do próximo deploy
🟡 MEDIUM (CVSS 4-6.9) — fix no próximo sprint
🟢 LOW (CVSS < 4)       — melhoria recomendada

Formato por finding:
| Finding | Severidade | arquivo:linha | Risco | Fix sugerido |

Salve em docs/security/audit-{YYYY-MM-DD}.md

SE encontrar módulos críticos (auth, payments, PII):
→ USE Skill tool: skill="agents-challenger" para revisão adversarial adicional
```

## Exemplos de uso

```
/quick-security-check
/quick-security-check src/auth/
/quick-security-check módulo de pagamentos
/quick-security-check pre-deploy
```

**Escopo:** $ARGUMENTS
