---
description: "Cria System Design Document completo: back-of-the-envelope, high-level architecture, data model, API design, scalability, reliability e trade-offs"
---

# Quick: System Design

Cria um SDD completo para o sistema em `$ARGUMENTS`.

## O que fazer

1. Leia `$ARGUMENTS` como descrição do sistema e escala esperada.
2. Se vazio, peça: "Descreva o sistema e a escala esperada."
3. Invoque imediatamente `agents-system-designer`.

## Instruções para o @system-designer

Use Skill tool com skill="agents-system-designer" e instrua:

```
Crie um SDD completo para: $ARGUMENTS

Seções obrigatórias:

## 1. Back-of-the-Envelope Estimation
- DAU/MAU estimado
- Read QPS (avg / peak)
- Write QPS (avg / peak)
- Storage: diário, anual, com replicação
- Bandwidth: ingress / egress

## 2. High-Level Architecture
- Componentes principais e como se comunicam
- Diagrama Mermaid ou ASCII

## 3. Data Model
- Entidades principais e schema
- Escolha de storage (SQL/NoSQL/Cache) com justificativa
- Partitioning/sharding strategy (se aplicável)

## 4. API Design
- Endpoints principais: método, parâmetros, response shape, error codes

## 5. Scalability & Reliability
- Horizontal scaling strategy
- Caching (onde e como)
- SLO: availability %, latência p99
- Failure modes e mitigações

## 6. Trade-offs
- Decisões de design com alternativas consideradas e justificativa

Salve em docs/system-design/sdd/{sistema-kebab-case}.md
```

## Exemplos de uso

```
/quick-system-design Sistema de notificações em tempo real para 500k usuários
/quick-system-design Feed de eventos com fanout para rede social
/quick-system-design URL shortener com 100M redirects/dia
/quick-system-design Chat system com presença em tempo real
```

**Sistema:** $ARGUMENTS
