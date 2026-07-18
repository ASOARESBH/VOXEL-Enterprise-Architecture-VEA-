# 002 - CATÁLOGO DE EVENTOS

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção  
**Classificação:** Especificação de Domínio

---

## 📋 Índice

1. [Objetivo](#objetivo)
2. [Escopo](#escopo)
3. [Contexto](#contexto)
4. [Requisitos](#requisitos)
5. [Princípios de Design](#princípios-de-design)
6. [Eventos de Study](#eventos-de-study)
7. [Eventos de Report](#eventos-de-report)
8. [Eventos de Patient](#eventos-de-patient)
9. [Eventos de User](#eventos-de-user)
10. [Eventos de Tenant](#eventos-de-tenant)
11. [Eventos de Integração](#eventos-de-integração)
12. [Versionamento de Eventos](#versionamento-de-eventos)
13. [Próximos Passos](#próximos-passos)

---

## Objetivo

Definir o catálogo completo de eventos de negócio da plataforma VOXEL HUB, especificando cada evento, seu payload, produtores, consumidores, políticas de retry e dead letter queue, servindo como base para implementação do event bus e integração entre módulos.

---

## Escopo

Este documento especifica:

- 15+ eventos de negócio principais
- Payload completo em JSON Schema para cada evento
- Produtor (qual serviço publica)
- Consumidores (quais serviços consomem)
- Política de retry e dead letter queue
- Exemplos práticos
- Versionamento semântico

Este documento **não** cobre:

- Implementação específica de message broker
- Configuração de infraestrutura
- Monitoramento de eventos (ver ADR-005)

---

## Contexto

O catálogo de eventos é o **coração da plataforma VOXEL HUB**. Eventos são a forma principal de comunicação entre módulos, permitindo desacoplamento, escalabilidade e auditoria completa.

**Princípio Fundamental:** Tudo que muda de estado dispara um evento.

---

## Requisitos

### Requisitos Funcionais

| # | Requisito | Descrição |
|---|-----------|-----------|
| RF1 | Eventos Estruturados | Cada evento tem schema bem definido |
| RF2 | Rastreabilidade | Cada evento tem trace_id e correlation_id |
| RF3 | Retry Automático | Eventos com falha são retentados |
| RF4 | Dead Letter Queue | Eventos que falham vão para DLQ |
| RF5 | Versionamento | Eventos podem evoluir sem quebrar |
| RF6 | Auditoria | Todos os eventos são auditados |

### Requisitos Não-Funcionais

| # | Requisito | Descrição |
|---|-----------|-----------|
| RNF1 | Latência | Publicação < 100ms |
| RNF2 | Throughput | 10.000+ eventos/segundo |
| RNF3 | Confiabilidade | At-least-once delivery |
| RNF4 | Ordenação | Eventos por entidade mantêm ordem |
| RNF5 | Retenção | Eventos retidos por 30 dias |

---

## Princípios de Design

### 1. Nomenclatura de Eventos

Formato: `entity.action` em snake_case

- Entidade em singular: `study`, `report`, `patient`
- Ação no passado: `created`, `updated`, `deleted`, `signed`
- Exemplo: `study.created`, `report.signed`

### 2. Payload Canônico

Cada evento contém:

```json
{
  "event_type": "string (ex: study.created)",
  "event_version": "string (semantic version)",
  "event_id": "uuid (unique event ID)",
  "timestamp": "ISO 8601 timestamp",
  "trace_id": "uuid (distributed tracing)",
  "correlation_id": "uuid (business correlation)",
  "tenant_id": "uuid (multi-tenancy)",
  "user_id": "uuid (who triggered)",
  "data": { /* entity-specific data */ },
  "metadata": { /* optional metadata */ }
}
```

### 3. Versionamento de Eventos

Cada evento segue Semantic Versioning:

- **MAJOR:** Mudanças que quebram (ex: remover campo obrigatório)
- **MINOR:** Adições que não quebram (ex: novo campo opcional)
- **PATCH:** Correções (ex: alterar descrição)

### 4. Retry Policy

- **Retry Count:** 3 tentativas
- **Backoff:** Exponencial (1s, 2s, 4s)
- **Max Delay:** 60 segundos
- **Dead Letter Queue:** Após falhas

### 5. Ordering Guarantee

- Eventos da mesma entidade mantêm ordem FIFO
- Eventos de entidades diferentes podem ser paralelos

---

## Eventos de Study

Eventos relacionados a estudos/exames.

### study.created

**Objetivo:** Novo estudo foi criado no sistema.

**Payload:**

```json
{
  "event_type": "study.created",
  "event_version": "1.0.0",
  "event_id": "550e8400-e29b-41d4-a716-446655440100",
  "timestamp": "2026-07-17T14:00:00Z",
  "trace_id": "550e8400-e29b-41d4-a716-446655440101",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440102",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "550e8400-e29b-41d4-a716-446655440001",
  "data": {
    "study_id": "550e8400-e29b-41d4-a716-446655440030",
    "patient_id": "550e8400-e29b-41d4-a716-446655440020",
    "organization_id": "550e8400-e29b-41d4-a716-446655440010",
    "study_uid": "1.2.840.113619.2.408.2.1.1.1.1.1",
    "accession_number": "ACC-2026-001234",
    "modality": "CT",
    "description": "Tomografia de Tórax com Contraste",
    "study_date": "2026-07-17",
    "priority": "routine"
  },
  "metadata": {
    "source": "pacs_module",
    "ip_address": "192.168.1.100"
  }
}
```

**JSON Schema:**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "study_id": { "type": "string", "format": "uuid" },
    "patient_id": { "type": "string", "format": "uuid" },
    "organization_id": { "type": "string", "format": "uuid" },
    "study_uid": { "type": "string" },
    "accession_number": { "type": "string" },
    "modality": { "enum": ["CT", "MR", "CR", "US", "MG", "DX"] },
    "description": { "type": "string" },
    "study_date": { "type": "string", "format": "date" },
    "priority": { "enum": ["routine", "urgent", "stat"] }
  },
  "required": ["study_id", "patient_id", "study_uid", "modality"]
}
```

**Produtor:** PACS Module

**Consumidores:**
- Routing Module (para roteamento automático)
- Notification Module (para notificar radiologistas)
- Audit Module (para auditoria)
- AI Module (para processamento de IA)

**Retry Policy:**
- Retry Count: 3
- Backoff: Exponencial
- Dead Letter Queue: `study.created.dlq`

**Eventos Relacionados:**
- Disparado por: `POST /studies`
- Dispara: `study.assigned`, `ai_processing.started`

---

### study.updated

**Objetivo:** Estudo foi atualizado.

**Payload:** Similar a `study.created`, com campo `changes` indicando o que mudou.

**Produtor:** PACS Module

**Consumidores:** Routing Module, Notification Module, Audit Module

---

### study.assigned

**Objetivo:** Estudo foi atribuído a um radiologista.

**Payload:**

```json
{
  "event_type": "study.assigned",
  "event_version": "1.0.0",
  "data": {
    "study_id": "550e8400-e29b-41d4-a716-446655440030",
    "radiologist_id": "550e8400-e29b-41d4-a716-446655440070",
    "assigned_at": "2026-07-17T14:05:00Z",
    "sla_minutes": 60
  }
}
```

**Produtor:** Routing Module

**Consumidores:** Notification Module, Audit Module, Worklist Module

---

### study.started

**Objetivo:** Radiologista iniciou a análise do estudo.

**Payload:**

```json
{
  "event_type": "study.started",
  "event_version": "1.0.0",
  "data": {
    "study_id": "550e8400-e29b-41d4-a716-446655440030",
    "radiologist_id": "550e8400-e29b-41d4-a716-446655440070",
    "started_at": "2026-07-17T14:10:00Z"
  }
}
```

**Produtor:** Viewer Module

**Consumidores:** Audit Module, Worklist Module

---

### study.completed

**Objetivo:** Análise do estudo foi concluída.

**Payload:**

```json
{
  "event_type": "study.completed",
  "event_version": "1.0.0",
  "data": {
    "study_id": "550e8400-e29b-41d4-a716-446655440030",
    "radiologist_id": "550e8400-e29b-41d4-a716-446655440070",
    "completed_at": "2026-07-17T14:45:00Z",
    "duration_minutes": 35
  }
}
```

**Produtor:** Reporting Module

**Consumidores:** Audit Module, Analytics Module

---

### study.archived

**Objetivo:** Estudo foi arquivado.

**Payload:**

```json
{
  "event_type": "study.archived",
  "event_version": "1.0.0",
  "data": {
    "study_id": "550e8400-e29b-41d4-a716-446655440030",
    "archived_at": "2026-07-17T15:00:00Z",
    "reason": "retention_policy"
  }
}
```

**Produtor:** PACS Module

**Consumidores:** Storage Module, Audit Module

---

## Eventos de Report

Eventos relacionados a laudos.

### report.created

**Objetivo:** Novo laudo foi criado.

**Payload:**

```json
{
  "event_type": "report.created",
  "event_version": "1.0.0",
  "data": {
    "report_id": "550e8400-e29b-41d4-a716-446655440060",
    "study_id": "550e8400-e29b-41d4-a716-446655440030",
    "radiologist_id": "550e8400-e29b-41d4-a716-446655440070",
    "created_at": "2026-07-17T14:10:00Z",
    "title": "Tomografia de Tórax"
  }
}
```

**Produtor:** Reporting Module

**Consumidores:** Audit Module, Notification Module

---

### report.saved

**Objetivo:** Laudo foi salvo (rascunho).

**Payload:** Similar a `report.created`.

**Produtor:** Reporting Module

**Consumidores:** Audit Module

---

### report.submitted_for_review

**Objetivo:** Laudo foi submetido para revisão.

**Payload:**

```json
{
  "event_type": "report.submitted_for_review",
  "event_version": "1.0.0",
  "data": {
    "report_id": "550e8400-e29b-41d4-a716-446655440060",
    "submitted_at": "2026-07-17T14:40:00Z",
    "submitted_by": "550e8400-e29b-41d4-a716-446655440070"
  }
}
```

**Produtor:** Reporting Module

**Consumidores:** Notification Module, Audit Module, Workflow Module

---

### report.signed

**Objetivo:** Laudo foi assinado digitalmente.

**Payload:**

```json
{
  "event_type": "report.signed",
  "event_version": "1.0.0",
  "data": {
    "report_id": "550e8400-e29b-41d4-a716-446655440060",
    "signed_at": "2026-07-17T14:50:00Z",
    "signed_by": "550e8400-e29b-41d4-a716-446655440070",
    "signature_algorithm": "SHA256withRSA",
    "certificate_cn": "Dr. Carlos Mendes"
  }
}
```

**Produtor:** Reporting Module

**Consumidores:** Notification Module, Portal Module, Audit Module, Compliance Module

---

### report.finished

**Objetivo:** Laudo foi finalizado e está pronto para entrega.

**Payload:**

```json
{
  "event_type": "report.finished",
  "event_version": "1.0.0",
  "data": {
    "report_id": "550e8400-e29b-41d4-a716-446655440060",
    "finished_at": "2026-07-17T14:55:00Z",
    "delivery_method": "portal"
  }
}
```

**Produtor:** Reporting Module

**Consumidores:** Portal Module, Notification Module, Audit Module

---

### report.reopened

**Objetivo:** Laudo foi reabertoado para correção.

**Payload:**

```json
{
  "event_type": "report.reopened",
  "event_version": "1.0.0",
  "data": {
    "report_id": "550e8400-e29b-41d4-a716-446655440060",
    "reopened_at": "2026-07-17T15:05:00Z",
    "reopened_by": "550e8400-e29b-41d4-a716-446655440070",
    "reason": "correction_needed"
  }
}
```

**Produtor:** Reporting Module

**Consumidores:** Audit Module, Notification Module

---

## Eventos de Patient

Eventos relacionados a pacientes.

### patient.created

**Objetivo:** Novo paciente foi criado.

**Payload:**

```json
{
  "event_type": "patient.created",
  "event_version": "1.0.0",
  "data": {
    "patient_id": "550e8400-e29b-41d4-a716-446655440020",
    "mrn": "MRN-2026-001234",
    "first_name": "João",
    "last_name": "Silva",
    "date_of_birth": "1980-05-15",
    "gender": "M",
    "created_at": "2026-07-17T10:00:00Z"
  }
}
```

**Produtor:** PACS Module

**Consumidores:** Audit Module, HIS Integration Module

---

### patient.updated

**Objetivo:** Dados do paciente foram atualizados.

**Payload:** Similar a `patient.created`, com campo `changes`.

**Produtor:** PACS Module

**Consumidores:** Audit Module, HIS Integration Module

---

## Eventos de User

Eventos relacionados a usuários.

### user.created

**Objetivo:** Novo usuário foi criado.

**Payload:**

```json
{
  "event_type": "user.created",
  "event_version": "1.0.0",
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440070",
    "email": "carlos.mendes@hospitalcentral.com.br",
    "role": "radiologist",
    "created_at": "2026-07-17T10:00:00Z"
  }
}
```

**Produtor:** User Management Module

**Consumidores:** Notification Module, Audit Module

---

### user.password_changed

**Objetivo:** Senha do usuário foi alterada.

**Payload:**

```json
{
  "event_type": "user.password_changed",
  "event_version": "1.0.0",
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440070",
    "changed_at": "2026-07-17T14:00:00Z",
    "changed_by": "550e8400-e29b-41d4-a716-446655440070"
  }
}
```

**Produtor:** User Management Module

**Consumidores:** Audit Module, Security Module

---

## Eventos de Tenant

Eventos relacionados a tenants.

### tenant.created

**Objetivo:** Novo tenant foi criado (novo cliente).

**Payload:**

```json
{
  "event_type": "tenant.created",
  "event_version": "1.0.0",
  "data": {
    "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Clínica Radiológica São Paulo",
    "plan": "professional",
    "created_at": "2026-07-17T10:00:00Z"
  }
}
```

**Produtor:** Tenant Management Module

**Consumidores:** Notification Module, Audit Module, Provisioning Module

---

## Eventos de Integração

Eventos relacionados a integrações.

### integration.failed

**Objetivo:** Integração com sistema externo falhou.

**Payload:**

```json
{
  "event_type": "integration.failed",
  "event_version": "1.0.0",
  "data": {
    "integration_id": "550e8400-e29b-41d4-a716-446655440080",
    "integration_type": "hl7",
    "failed_at": "2026-07-17T14:00:00Z",
    "error_code": "CONNECTION_TIMEOUT",
    "error_message": "Timeout connecting to HIS",
    "retry_count": 3
  }
}
```

**Produtor:** Integration Module

**Consumidores:** Notification Module, Audit Module, Alerting Module

---

## Versionamento de Eventos

### Evolução Compatível

Quando um evento evolui:

**Versão 1.0.0:**
```json
{
  "event_type": "study.created",
  "event_version": "1.0.0",
  "data": {
    "study_id": "...",
    "patient_id": "..."
  }
}
```

**Versão 1.1.0 (MINOR - novo campo opcional):**
```json
{
  "event_type": "study.created",
  "event_version": "1.1.0",
  "data": {
    "study_id": "...",
    "patient_id": "...",
    "ai_enabled": true  // novo campo opcional
  }
}
```

**Versão 2.0.0 (MAJOR - mudança que quebra):**
```json
{
  "event_type": "study.created",
  "event_version": "2.0.0",
  "data": {
    "study_id": "...",
    "patient_id": "...",
    "organization_id": "..."  // campo agora obrigatório
  }
}
```

---

## Próximos Passos

### Imediato

- [ ] Implementar event bus (RabbitMQ/Kafka)
- [ ] Implementar retry policy
- [ ] Implementar dead letter queue
- [ ] Implementar event versioning

### Curto Prazo

- [ ] Implementar event sourcing
- [ ] Implementar event replay
- [ ] Implementar event monitoring
- [ ] Implementar event analytics

### Médio Prazo

- [ ] Adicionar novos eventos conforme necessário
- [ ] Implementar event correlation
- [ ] Implementar event filtering
- [ ] Implementar event transformation

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [001_CANONICAL_DATA_MODEL.md](./001_CANONICAL_DATA_MODEL.md) | [ADR-003](../adr/ADR-003-module-communication.md) | [ADR-005](../adr/ADR-005-audit-traceability.md)

> **Relacionado:** [003_API_CONTRACT.md](./003_API_CONTRACT.md) | [004_WORKFLOW_SPECIFICATION.md](./004_WORKFLOW_SPECIFICATION.md)
