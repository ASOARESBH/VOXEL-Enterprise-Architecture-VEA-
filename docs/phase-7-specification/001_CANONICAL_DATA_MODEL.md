# 001 - MODELO DE DADOS CANÔNICO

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
6. [Entidades Core](#entidades-core)
7. [Entidades de Suporte](#entidades-de-suporte)
8. [Relacionamentos](#relacionamentos)
9. [Versionamento](#versionamento)
10. [Validação](#validação)
11. [Próximos Passos](#próximos-passos)

---

## Objetivo

Definir o modelo de dados canônico da plataforma VOXEL HUB, especificando todas as entidades de domínio, seus campos, relacionamentos, validações e regras de negócio, servindo como referência única para implementação de todas as camadas da plataforma.

---

## Escopo

Este documento especifica:

- 19 entidades de domínio principais
- Campos, tipos, validações e constraints
- Relacionamentos entre entidades
- Versionamento semântico
- JSON Schema para cada entidade
- Exemplos práticos
- Regras de negócio
- Eventos disparados

Este documento **não** cobre:

- Implementação específica de banco de dados
- Queries e índices (ver 008_DATABASE_CANONICAL_MODEL.md)
- APIs (ver 003_API_CONTRACT.md)
- Workflows (ver 004_WORKFLOW_SPECIFICATION.md)

---

## Contexto

O modelo de dados canônico é a **fonte única de verdade** para toda a plataforma VOXEL HUB. Todas as camadas (API, banco de dados, eventos, UI) devem se conformar a este modelo.

**Princípio Fundamental:** Um modelo único, múltiplas representações.

---

## Requisitos

### Requisitos Funcionais

| # | Requisito | Descrição |
|---|-----------|-----------|
| RF1 | Modelo Único | Um modelo canônico para toda a plataforma |
| RF2 | Versionamento | Suportar evolução de modelo sem quebrar compatibilidade |
| RF3 | Validação | Validação centralizada de dados |
| RF4 | Rastreabilidade | Rastrear origem e mudanças de dados |
| RF5 | Auditoria | Registrar todas as mudanças |
| RF6 | Multi-Tenancy | Isolamento de dados por tenant |

### Requisitos Não-Funcionais

| # | Requisito | Descrição |
|---|-----------|-----------|
| RNF1 | Extensibilidade | Permitir campos customizáveis |
| RNF2 | Performance | Modelo otimizado para query |
| RNF3 | Escalabilidade | Suportar crescimento de dados |
| RNF4 | Consistência | Garantir integridade referencial |
| RNF5 | Documentação | Cada campo deve ser documentado |

---

## Princípios de Design

### 1. Modelo Único, Múltiplas Representações

Um modelo canônico é representado de diferentes formas:

- **JSON Schema** — Para validação e documentação
- **SQL** — Para persistência
- **Protobuf** — Para comunicação eficiente
- **OpenAPI** — Para APIs REST
- **GraphQL** — Para queries flexíveis

### 2. Versionamento Semântico

O modelo evolui sem quebrar compatibilidade:

- **MAJOR:** Mudanças que quebram (ex: remover campo obrigatório)
- **MINOR:** Adições que não quebram (ex: novo campo opcional)
- **PATCH:** Correções (ex: alterar descrição)

### 3. Isolamento Multi-Tenant

Todas as entidades incluem `tenant_id` para isolamento lógico.

### 4. Auditoria Completa

Todas as entidades incluem campos de auditoria:
- `created_at`, `updated_at`
- `created_by`, `updated_by`
- `version` (otimistic locking)
- `trace_id`, `correlation_id`

### 5. Eventos de Negócio

Mudanças em entidades disparam eventos:
- `entity.created`
- `entity.updated`
- `entity.deleted`

---

## Entidades Core

As entidades core representam o fluxo clínico principal.

### 1. Tenant

**Descrição:** Representa um cliente/organização na plataforma SaaS.

**Campos:**

```json
{
  "id": "uuid",
  "name": "string (1-255 chars)",
  "slug": "string (unique, lowercase)",
  "status": "enum: active, inactive, suspended",
  "plan": "enum: starter, professional, enterprise",
  "max_users": "integer",
  "max_storage_gb": "integer",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer (default: 1)",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**JSON Schema:**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "id": { "type": "string", "format": "uuid" },
    "name": { "type": "string", "minLength": 1, "maxLength": 255 },
    "slug": { "type": "string", "pattern": "^[a-z0-9-]+$" },
    "status": { "enum": ["active", "inactive", "suspended"] },
    "plan": { "enum": ["starter", "professional", "enterprise"] },
    "max_users": { "type": "integer", "minimum": 1 },
    "max_storage_gb": { "type": "integer", "minimum": 10 }
  },
  "required": ["id", "name", "slug", "status", "plan"]
}
```

**Exemplo:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Clínica Radiológica São Paulo",
  "slug": "clinica-sp",
  "status": "active",
  "plan": "professional",
  "max_users": 50,
  "max_storage_gb": 500,
  "created_at": "2026-01-15T10:30:00Z",
  "updated_at": "2026-07-17T14:22:00Z",
  "created_by": "550e8400-e29b-41d4-a716-446655440001",
  "updated_by": "550e8400-e29b-41d4-a716-446655440001",
  "version": 3,
  "trace_id": "550e8400-e29b-41d4-a716-446655440002",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440003"
}
```

**Regras de Negócio:**

- Slug deve ser único globalmente
- Status pode ser alterado apenas por administrador
- Plano determina limites de usuários e armazenamento
- Não pode ser deletado, apenas desativado

**Eventos:**

- `tenant.created` — Novo tenant criado
- `tenant.updated` — Tenant atualizado
- `tenant.suspended` — Tenant suspenso

**Relacionamentos:**

- 1:N com `User` (um tenant tem muitos usuários)
- 1:N com `Organization` (um tenant tem muitas organizações)

---

### 2. Organization

**Descrição:** Representa uma organização dentro de um tenant (ex: hospital, clínica).

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "name": "string (1-255 chars)",
  "type": "enum: hospital, clinic, diagnostic_center, office",
  "cnpj": "string (14 digits, unique per tenant)",
  "address": "string",
  "city": "string",
  "state": "string (2 chars)",
  "zip_code": "string",
  "phone": "string",
  "email": "string (email format)",
  "status": "enum: active, inactive",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Exemplo:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440010",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Hospital Central São Paulo",
  "type": "hospital",
  "cnpj": "12345678000195",
  "address": "Av. Paulista, 1000",
  "city": "São Paulo",
  "state": "SP",
  "zip_code": "01311-100",
  "phone": "+55 11 3000-0000",
  "email": "contato@hospitalcentral.com.br",
  "status": "active",
  "created_at": "2026-01-15T10:30:00Z",
  "updated_at": "2026-07-17T14:22:00Z",
  "created_by": "550e8400-e29b-41d4-a716-446655440001",
  "updated_by": "550e8400-e29b-41d4-a716-446655440001",
  "version": 2,
  "trace_id": "550e8400-e29b-41d4-a716-446655440011",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440012"
}
```

**Regras de Negócio:**

- CNPJ deve ser único por tenant
- Endereço é obrigatório
- Status pode ser alterado apenas por administrador
- Não pode ser deletado, apenas desativado

**Eventos:**

- `organization.created`
- `organization.updated`

**Relacionamentos:**

- N:1 com `Tenant` (muitas organizações por tenant)
- 1:N com `Department` (uma organização tem muitos departamentos)
- 1:N com `User` (uma organização tem muitos usuários)

---

### 3. Patient

**Descrição:** Representa um paciente.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "mrn": "string (Medical Record Number, unique per tenant)",
  "first_name": "string (1-100 chars)",
  "last_name": "string (1-100 chars)",
  "date_of_birth": "date (YYYY-MM-DD)",
  "gender": "enum: M, F, O, U",
  "cpf": "string (11 digits, optional)",
  "email": "string (email format, optional)",
  "phone": "string (optional)",
  "address": "string (optional)",
  "city": "string (optional)",
  "state": "string (2 chars, optional)",
  "zip_code": "string (optional)",
  "status": "enum: active, inactive, deceased",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Exemplo:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440020",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "mrn": "MRN-2026-001234",
  "first_name": "João",
  "last_name": "Silva",
  "date_of_birth": "1980-05-15",
  "gender": "M",
  "cpf": "12345678901",
  "email": "joao.silva@email.com",
  "phone": "+55 11 98765-4321",
  "address": "Rua das Flores, 123",
  "city": "São Paulo",
  "state": "SP",
  "zip_code": "01234-567",
  "status": "active",
  "created_at": "2026-06-01T08:00:00Z",
  "updated_at": "2026-07-17T14:22:00Z",
  "created_by": "550e8400-e29b-41d4-a716-446655440001",
  "updated_by": "550e8400-e29b-41d4-a716-446655440001",
  "version": 1,
  "trace_id": "550e8400-e29b-41d4-a716-446655440021",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440022"
}
```

**Regras de Negócio:**

- MRN deve ser único por tenant
- CPF deve ser validado (se fornecido)
- Email deve ser validado (se fornecido)
- Data de nascimento não pode ser no futuro
- Gênero segue padrão HL7 (M, F, O, U)

**Eventos:**

- `patient.created`
- `patient.updated`

**Relacionamentos:**

- N:1 com `Tenant`
- 1:N com `Study` (um paciente tem muitos estudos)

---

### 4. Study

**Descrição:** Representa um exame/estudo de imagem.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "patient_id": "uuid (foreign key)",
  "organization_id": "uuid (foreign key)",
  "study_uid": "string (DICOM StudyInstanceUID, unique globally)",
  "accession_number": "string (unique per organization)",
  "modality": "enum: CT, MR, CR, US, MG, DX, etc",
  "description": "string (1-500 chars)",
  "study_date": "date (YYYY-MM-DD)",
  "study_time": "time (HH:MM:SS)",
  "referring_physician": "string (optional)",
  "status": "enum: pending, in_progress, completed, archived",
  "priority": "enum: routine, urgent, stat",
  "orthanc_study_id": "string (ID no servidor Orthanc)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Exemplo:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440030",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "patient_id": "550e8400-e29b-41d4-a716-446655440020",
  "organization_id": "550e8400-e29b-41d4-a716-446655440010",
  "study_uid": "1.2.840.113619.2.408.2.1.1.1.1.1",
  "accession_number": "ACC-2026-001234",
  "modality": "CT",
  "description": "Tomografia de Tórax com Contraste",
  "study_date": "2026-07-17",
  "study_time": "14:30:00",
  "referring_physician": "Dr. Carlos Mendes",
  "status": "completed",
  "priority": "routine",
  "orthanc_study_id": "a1b2c3d4e5f6g7h8",
  "created_at": "2026-07-17T14:00:00Z",
  "updated_at": "2026-07-17T14:45:00Z",
  "created_by": "550e8400-e29b-41d4-a716-446655440001",
  "updated_by": "550e8400-e29b-41d4-a716-446655440001",
  "version": 2,
  "trace_id": "550e8400-e29b-41d4-a716-446655440031",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440032"
}
```

**Regras de Negócio:**

- StudyUID deve ser único globalmente
- AccessionNumber deve ser único por organização
- Status segue fluxo: pending → in_progress → completed → archived
- Não pode ser deletado, apenas arquivado
- Data do estudo não pode ser no futuro

**Eventos:**

- `study.created`
- `study.updated`
- `study.started`
- `study.completed`
- `study.archived`

**Relacionamentos:**

- N:1 com `Patient`
- N:1 com `Organization`
- 1:N com `Series`
- 1:N com `Report`

---

### 5. Series

**Descrição:** Representa uma série de imagens dentro de um estudo.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "study_id": "uuid (foreign key)",
  "series_uid": "string (DICOM SeriesInstanceUID, unique globally)",
  "series_number": "integer",
  "description": "string (1-255 chars)",
  "modality": "enum: CT, MR, CR, US, MG, etc",
  "body_part": "string (ex: CHEST, ABDOMEN)",
  "instance_count": "integer (number of DICOM instances)",
  "orthanc_series_id": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Exemplo:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440040",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "study_id": "550e8400-e29b-41d4-a716-446655440030",
  "series_uid": "1.2.840.113619.2.408.2.1.1.1.1.2",
  "series_number": 1,
  "description": "Corte Axial",
  "modality": "CT",
  "body_part": "CHEST",
  "instance_count": 256,
  "orthanc_series_id": "b2c3d4e5f6g7h8i9",
  "created_at": "2026-07-17T14:00:00Z",
  "updated_at": "2026-07-17T14:00:00Z",
  "created_by": "550e8400-e29b-41d4-a716-446655440001",
  "updated_by": "550e8400-e29b-41d4-a716-446655440001",
  "version": 1,
  "trace_id": "550e8400-e29b-41d4-a716-446655440041",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440042"
}
```

**Regras de Negócio:**

- SeriesUID deve ser único globalmente
- SeriesNumber deve ser único por estudo
- InstanceCount deve ser > 0
- Não pode ser deletado

**Eventos:**

- `series.created`
- `series.updated`

**Relacionamentos:**

- N:1 com `Study`
- 1:N com `Instance`

---

### 6. Instance

**Descrição:** Representa uma instância DICOM individual.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "series_id": "uuid (foreign key)",
  "sop_uid": "string (DICOM SOPInstanceUID, unique globally)",
  "instance_number": "integer",
  "file_size_bytes": "integer",
  "orthanc_instance_id": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Exemplo:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440050",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "series_id": "550e8400-e29b-41d4-a716-446655440040",
  "sop_uid": "1.2.840.113619.2.408.2.1.1.1.1.3",
  "instance_number": 1,
  "file_size_bytes": 524288,
  "orthanc_instance_id": "c3d4e5f6g7h8i9j0",
  "created_at": "2026-07-17T14:00:00Z",
  "updated_at": "2026-07-17T14:00:00Z",
  "created_by": "550e8400-e29b-41d4-a716-446655440001",
  "updated_by": "550e8400-e29b-41d4-a716-446655440001",
  "version": 1,
  "trace_id": "550e8400-e29b-41d4-a716-446655440051",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440052"
}
```

**Regras de Negócio:**

- SOPInstanceUID deve ser único globalmente
- InstanceNumber deve ser único por série
- FileSize deve ser > 0
- Não pode ser deletado

**Eventos:**

- `instance.created`

**Relacionamentos:**

- N:1 com `Series`

---

### 7. Report

**Descrição:** Representa um laudo radiológico.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "study_id": "uuid (foreign key)",
  "radiologist_id": "uuid (foreign key, User)",
  "status": "enum: draft, in_review, signed, archived",
  "title": "string (1-255 chars)",
  "findings": "text (conteúdo do laudo)",
  "impression": "text (impressão diagnóstica)",
  "recommendations": "text (recomendações)",
  "signed_at": "timestamp (optional)",
  "signed_by": "uuid (optional, User)",
  "digital_signature": "string (optional, certificado A1/A3)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Exemplo:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440060",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "study_id": "550e8400-e29b-41d4-a716-446655440030",
  "radiologist_id": "550e8400-e29b-41d4-a716-446655440070",
  "status": "signed",
  "title": "Tomografia de Tórax",
  "findings": "Presença de nódulo pulmonar de 8mm no lobo superior direito...",
  "impression": "Nódulo pulmonar suspeito. Recomenda-se seguimento.",
  "recommendations": "Tomografia de seguimento em 3 meses.",
  "signed_at": "2026-07-17T15:30:00Z",
  "signed_by": "550e8400-e29b-41d4-a716-446655440070",
  "digital_signature": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...",
  "created_at": "2026-07-17T14:00:00Z",
  "updated_at": "2026-07-17T15:30:00Z",
  "created_by": "550e8400-e29b-41d4-a716-446655440001",
  "updated_by": "550e8400-e29b-41d4-a716-446655440070",
  "version": 3,
  "trace_id": "550e8400-e29b-41d4-a716-446655440061",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440062"
}
```

**Regras de Negócio:**

- Status segue fluxo: draft → in_review → signed → archived
- Apenas radiologista pode criar/editar
- Assinatura digital é obrigatória para status "signed"
- Não pode ser deletado, apenas arquivado
- Findings e Impression são obrigatórios

**Eventos:**

- `report.created`
- `report.updated`
- `report.submitted_for_review`
- `report.signed`
- `report.archived`

**Relacionamentos:**

- N:1 com `Study`
- N:1 com `User` (radiologist)
- 1:N com `Attachment` (imagens, PDFs anexados)

---

## Entidades de Suporte

As entidades de suporte complementam o fluxo clínico e operacional.

### 8. User

**Descrição:** Representa um usuário da plataforma.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "organization_id": "uuid (foreign key, optional)",
  "email": "string (unique per tenant)",
  "password_hash": "string (bcrypt)",
  "first_name": "string (1-100 chars)",
  "last_name": "string (1-100 chars)",
  "role": "enum: admin, radiologist, technician, manager, viewer",
  "crm": "string (optional, for radiologists)",
  "crm_state": "string (2 chars, optional)",
  "specialties": "array of strings (optional)",
  "phone": "string (optional)",
  "status": "enum: active, inactive, suspended",
  "last_login_at": "timestamp (optional)",
  "mfa_enabled": "boolean (default: false)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Exemplo:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440070",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "organization_id": "550e8400-e29b-41d4-a716-446655440010",
  "email": "carlos.mendes@hospitalcentral.com.br",
  "password_hash": "$2b$12$...",
  "first_name": "Carlos",
  "last_name": "Mendes",
  "role": "radiologist",
  "crm": "123456",
  "crm_state": "SP",
  "specialties": ["Radiologia Geral", "Tomografia"],
  "phone": "+55 11 98765-4321",
  "status": "active",
  "last_login_at": "2026-07-17T14:30:00Z",
  "mfa_enabled": true,
  "created_at": "2026-01-15T10:30:00Z",
  "updated_at": "2026-07-17T14:22:00Z",
  "created_by": "550e8400-e29b-41d4-a716-446655440001",
  "updated_by": "550e8400-e29b-41d4-a716-446655440001",
  "version": 2,
  "trace_id": "550e8400-e29b-41d4-a716-446655440071",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440072"
}
```

**Regras de Negócio:**

- Email deve ser único por tenant
- CRM deve ser validado (se fornecido)
- Radiologista deve ter CRM válido
- Senha deve ter mínimo 12 caracteres
- MFA é obrigatório para radiologistas
- Não pode ser deletado, apenas desativado

**Eventos:**

- `user.created`
- `user.updated`
- `user.password_changed`
- `user.mfa_enabled`
- `user.suspended`

**Relacionamentos:**

- N:1 com `Tenant`
- N:1 com `Organization` (opcional)
- 1:N com `Report` (laudos criados)
- 1:N com `AuditLog`

---

### 9. Department

**Descrição:** Representa um departamento dentro de uma organização.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "organization_id": "uuid (foreign key)",
  "name": "string (1-255 chars)",
  "type": "enum: radiology, cardiology, ultrasound, mammography",
  "manager_id": "uuid (User, optional)",
  "status": "enum: active, inactive",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- Nome deve ser único por organização
- Tipo define equipamentos disponíveis
- Manager deve ser usuário com role manager ou admin

**Eventos:**

- `department.created`
- `department.updated`

**Relacionamentos:**

- N:1 com `Organization`
- 1:N com `Equipment`
- 1:N com `User`

---

### 10. Equipment

**Descrição:** Representa um equipamento de imagem.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "department_id": "uuid (foreign key)",
  "name": "string (1-255 chars)",
  "modality": "enum: CT, MR, CR, US, MG, DX, etc",
  "manufacturer": "string (ex: Siemens, GE, Philips)",
  "model": "string",
  "serial_number": "string (unique)",
  "aet": "string (DICOM AE Title)",
  "ip_address": "string (IP address)",
  "port": "integer (DICOM port)",
  "status": "enum: active, maintenance, inactive",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- Serial number deve ser único globalmente
- AE Title deve ser único por tenant
- IP address deve ser validado
- Port deve estar entre 1024 e 65535

**Eventos:**

- `equipment.created`
- `equipment.updated`
- `equipment.status_changed`

**Relacionamentos:**

- N:1 com `Department`
- 1:N com `Study` (estudos adquiridos)

---

### 11. Modality

**Descrição:** Representa uma modalidade de imagem (tipo de equipamento).

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "code": "string (2-4 chars, ex: CT, MR, CR, US, MG, DX)",
  "name": "string (ex: Computed Tomography)",
  "description": "text",
  "icon_url": "string (optional)",
  "status": "enum: active, inactive",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- Code deve ser único por tenant
- Code deve estar em maiúsculas
- Code deve seguir padrão DICOM

**Eventos:**

- `modality.created`
- `modality.updated`

**Relacionamentos:**

- 1:N com `Study`
- 1:N com `Equipment`

---

### 12. Worklist

**Descrição:** Representa uma lista de trabalho de estudos a processar.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "study_id": "uuid (foreign key)",
  "radiologist_id": "uuid (User, optional)",
  "status": "enum: pending, assigned, in_progress, completed, rejected",
  "priority": "enum: routine, urgent, stat",
  "assigned_at": "timestamp (optional)",
  "started_at": "timestamp (optional)",
  "completed_at": "timestamp (optional)",
  "sla_minutes": "integer (SLA em minutos)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- Status segue fluxo: pending → assigned → in_progress → completed
- SLA é calculado baseado em prioridade
- Apenas radiologista pode marcar como in_progress

**Eventos:**

- `worklist.created`
- `worklist.assigned`
- `worklist.started`
- `worklist.completed`
- `worklist.rejected`

**Relacionamentos:**

- N:1 com `Study`
- N:1 com `User` (radiologist)

---

### 13. Notification

**Descrição:** Representa uma notificação para usuário.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "user_id": "uuid (User, foreign key)",
  "type": "enum: study_assigned, report_ready, system_alert, workflow_update",
  "title": "string (1-255 chars)",
  "message": "text",
  "related_entity_id": "uuid (optional, Study/Report/etc)",
  "read_at": "timestamp (optional)",
  "channel": "enum: in_app, email, sms, push",
  "status": "enum: pending, sent, failed",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- Cada notificação é para um usuário específico
- Status segue fluxo: pending → sent
- Se falhar, pode ser retentado

**Eventos:**

- `notification.created`
- `notification.sent`
- `notification.read`

**Relacionamentos:**

- N:1 com `User`

---

### 14. Audit

**Descrição:** Representa um registro de auditoria.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "user_id": "uuid (User, foreign key)",
  "action": "enum: create, read, update, delete, sign, export",
  "entity_type": "string (ex: Study, Report, Patient)",
  "entity_id": "uuid",
  "old_values": "json (valores anteriores)",
  "new_values": "json (novos valores)",
  "ip_address": "string",
  "user_agent": "string",
  "status": "enum: success, failure",
  "error_message": "string (optional)",
  "created_at": "timestamp",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- Imutável após criação
- Retenção mínima de 7 anos
- Não pode ser deletado
- Deve incluir IP e User Agent

**Eventos:**

- Nenhum (é resultado de outros eventos)

**Relacionamentos:**

- N:1 com `User`

---

### 15. AI Result

**Descrição:** Representa resultado de análise de IA.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "study_id": "uuid (foreign key)",
  "series_id": "uuid (foreign key, optional)",
  "ai_model": "string (ex: nodule-detection-v2.1)",
  "ai_model_version": "string (semantic version)",
  "findings": "json (resultados estruturados)",
  "confidence_score": "float (0.0 - 1.0)",
  "processing_time_ms": "integer",
  "status": "enum: pending, completed, failed",
  "error_message": "string (optional)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- ConfidenceScore deve estar entre 0.0 e 1.0
- Status segue fluxo: pending → completed ou failed
- Não pode ser deletado, apenas arquivado

**Eventos:**

- `ai_result.created`
- `ai_result.completed`
- `ai_result.failed`

**Relacionamentos:**

- N:1 com `Study`
- N:1 com `Series` (opcional)

---

### 16. Attachment

**Descrição:** Representa um arquivo anexado a um laudo.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "report_id": "uuid (foreign key)",
  "file_name": "string (1-255 chars)",
  "file_type": "string (mime type, ex: application/pdf)",
  "file_size_bytes": "integer",
  "file_url": "string (S3 URL)",
  "file_hash": "string (SHA256)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- Arquivo deve estar em S3 ou storage seguro
- Hash deve ser validado
- Tamanho máximo: 100MB
- Tipos permitidos: PDF, PNG, JPG, DICOM

**Eventos:**

- `attachment.created`
- `attachment.deleted`

**Relacionamentos:**

- N:1 com `Report`

---

### 17. Webhook

**Descrição:** Representa um webhook configurado para eventos.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "organization_id": "uuid (foreign key, optional)",
  "url": "string (HTTPS URL)",
  "events": "array of strings (ex: [\"study.created\", \"report.signed\"])",
  "headers": "json (custom headers)",
  "secret": "string (HMAC secret)",
  "status": "enum: active, inactive, failed",
  "retry_count": "integer (default: 3)",
  "timeout_seconds": "integer (default: 30)",
  "last_triggered_at": "timestamp (optional)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- URL deve ser HTTPS
- Secret deve ter mínimo 32 caracteres
- Retry automático com backoff exponencial
- Timeout máximo: 60 segundos

**Eventos:**

- `webhook.created`
- `webhook.updated`
- `webhook.triggered`
- `webhook.failed`

**Relacionamentos:**

- N:1 com `Organization` (opcional)

---

### 18. Integration

**Descrição:** Representa uma integração com sistema externo.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "organization_id": "uuid (foreign key, optional)",
  "type": "enum: hl7, fhir, orthanc, epic, cerner, tasy, philips",
  "name": "string (1-255 chars)",
  "endpoint_url": "string",
  "api_key": "string (encrypted)",
  "username": "string (encrypted, optional)",
  "password": "string (encrypted, optional)",
  "status": "enum: active, inactive, error",
  "last_sync_at": "timestamp (optional)",
  "last_error": "string (optional)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- API key deve estar criptografado
- Endpoint deve ser validado
- Status segue fluxo: active → error → inactive
- Sincronização automática conforme configuração

**Eventos:**

- `integration.created`
- `integration.updated`
- `integration.synced`
- `integration.failed`

**Relacionamentos:**

- N:1 com `Organization` (opcional)

---

### 19. API Key

**Descrição:** Representa uma chave de API para acesso programático.

**Campos:**

```json
{
  "id": "uuid",
  "tenant_id": "uuid (foreign key)",
  "name": "string (1-255 chars)",
  "key_hash": "string (bcrypt, unique)",
  "scopes": "array of strings (ex: [\"read:studies\", \"write:reports\"])",
  "rate_limit": "integer (requests per minute)",
  "status": "enum: active, revoked",
  "last_used_at": "timestamp (optional)",
  "expires_at": "timestamp (optional)",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "created_by": "uuid (user_id)",
  "updated_by": "uuid (user_id)",
  "version": "integer",
  "trace_id": "uuid",
  "correlation_id": "uuid"
}
```

**Regras de Negócio:**

- Key deve ser gerada aleatoriamente (256 bits)
- Key é mostrada apenas uma vez na criação
- Scopes definem permissões
- Rate limit é obrigatório
- Pode expirar automaticamente

**Eventos:**

- `api_key.created`
- `api_key.revoked`
- `api_key.used`

**Relacionamentos:**

- N:1 com `Tenant`

---

## Relacionamentos

```mermaid
graph LR
    Tenant["Tenant"]
    Organization["Organization"]
    Patient["Patient"]
    Study["Study"]
    Series["Series"]
    Instance["Instance"]
    Report["Report"]
    User["User"]
    
    Tenant -->|1:N| Organization
    Tenant -->|1:N| Patient
    Tenant -->|1:N| User
    Organization -->|1:N| Study
    Organization -->|1:N| User
    Patient -->|1:N| Study
    Study -->|1:N| Series
    Study -->|1:N| Report
    Series -->|1:N| Instance
    Report -->|N:1| User
    
    style Tenant fill:#90EE90
    style Organization fill:#90EE90
    style Patient fill:#FFD700
    style Study fill:#FFD700
    style Series fill:#87CEEB
    style Instance fill:#87CEEB
    style Report fill:#DDA0DD
    style User fill:#DDA0DD
```

---

## Versionamento

### Versionamento de Entidades

Cada entidade segue **Semantic Versioning**:

- **MAJOR:** Mudanças que quebram compatibilidade (ex: remover campo obrigatório)
- **MINOR:** Adições que não quebram (ex: novo campo opcional)
- **PATCH:** Correções (ex: alterar descrição)

### Versionamento de Modelo

O modelo canônico como um todo também é versionado:

- **Versão Atual:** 1.0.0
- **Próxima Versão:** 1.1.0 (adição de entidades de suporte)

---

## Validação

### Validação de Campos

Cada campo tem validações específicas:

- **Tipo:** string, integer, date, timestamp, uuid, enum
- **Tamanho:** minLength, maxLength
- **Padrão:** regex pattern
- **Obrigatoriedade:** required, optional
- **Unicidade:** unique, unique per tenant
- **Referência:** foreign key

### Validação de Relacionamentos

- Referência deve existir
- Tenant deve ser consistente
- Não deve haver ciclos

---

## Próximos Passos

### Imediato

- [ ] Completar especificação de entidades de suporte
- [ ] Definir campos customizáveis
- [ ] Definir validações de negócio

### Curto Prazo

- [ ] Criar JSON Schema para cada entidade
- [ ] Criar exemplos completos
- [ ] Validar com stakeholders

### Médio Prazo

- [ ] Gerar código de validação
- [ ] Gerar documentação de API
- [ ] Implementar modelo em banco de dados

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [ADR-002](../adr/ADR-002-canonical-data-model.md) | [PHASE_7_GOVERNANCE.md](../PHASE_7_GOVERNANCE.md)

> **Relacionado:** [002_EVENT_CATALOG.md](./002_EVENT_CATALOG.md) | [003_API_CONTRACT.md](./003_API_CONTRACT.md) | [008_DATABASE_CANONICAL_MODEL.md](./008_DATABASE_CANONICAL_MODEL.md)
