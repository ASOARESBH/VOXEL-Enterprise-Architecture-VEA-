# 003 - CONTRATO DE APIs

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção  
**Classificação:** Especificação de Interface

---

## 📋 Índice

1. [Objetivo](#objetivo)
2. [Escopo](#escopo)
3. [Contexto](#contexto)
4. [Requisitos](#requisitos)
5. [Princípios de Design](#princípios-de-design)
6. [Autenticação e Autorização](#autenticação-e-autorização)
7. [Endpoints de Patient](#endpoints-de-patient)
8. [Endpoints de Study](#endpoints-de-study)
9. [Endpoints de Report](#endpoints-de-report)
10. [Endpoints de User](#endpoints-de-user)
11. [Endpoints de Organization](#endpoints-de-organization)
12. [Códigos de Erro](#códigos-de-erro)
13. [OpenAPI Specification](#openapi-specification)
14. [Próximos Passos](#próximos-passos)

---

## Objetivo

Definir o contrato completo de APIs REST da plataforma VOXEL HUB, especificando todos os endpoints, request/response, headers, autenticação, autorização, códigos de erro e exemplos, servindo como base para geração automática de documentação Swagger/OpenAPI e implementação de cliente e servidor.

---

## Escopo

Este documento especifica:

- 30+ endpoints REST
- Request e response para cada endpoint
- Headers obrigatórios e opcionais
- Autenticação JWT
- Autorização baseada em roles
- Códigos de erro HTTP
- Exemplos práticos
- OpenAPI 3.0 specification

Este documento **não** cobre:

- Implementação específica de framework
- Configuração de servidor
- Deployment

---

## Contexto

As APIs REST são a interface principal da plataforma VOXEL HUB. Todas as operações passam por APIs, permitindo auditoria, autenticação, autorização e rastreabilidade completas.

**Princípio Fundamental:** Tudo é uma API, tudo é versionado, tudo é auditado.

---

## Requisitos

### Requisitos Funcionais

| # | Requisito | Descrição |
|---|-----------|-----------|
| RF1 | CRUD Completo | Criar, ler, atualizar, deletar para cada entidade |
| RF2 | Filtros e Paginação | Suportar filtros e paginação em listagens |
| RF3 | Validação | Validação de entrada em todos os endpoints |
| RF4 | Versionamento | APIs versionadas (v1, v2, etc) |
| RF5 | Rate Limiting | Proteção contra abuso |
| RF6 | Rastreabilidade | Cada requisição tem trace_id |

### Requisitos Não-Funcionais

| # | Requisito | Descrição |
|---|-----------|-----------|
| RNF1 | Latência | Resposta < 200ms P99 |
| RNF2 | Throughput | 1.000+ requisições/segundo |
| RNF3 | Disponibilidade | 99.9% uptime |
| RNF4 | Segurança | HTTPS, JWT, rate limiting |
| RNF5 | Documentação | OpenAPI 3.0 completo |

---

## Princípios de Design

### 1. Versionamento de APIs

Formato: `/api/v1/resource`

- Versão na URL
- Mudanças que quebram requerem nova versão
- Versão anterior suportada por 6 meses

### 2. Nomenclatura de Recursos

- Plural para coleções: `/patients`, `/studies`
- Singular para item: `/patients/{id}`
- Ações como subrecursos: `/studies/{id}/assign`

### 3. Métodos HTTP

- `GET` — Leitura (seguro, idempotente)
- `POST` — Criação (não-idempotente)
- `PUT` — Atualização completa (idempotente)
- `PATCH` — Atualização parcial (idempotente)
- `DELETE` — Deleção (idempotente)

### 4. Status HTTP

- `200 OK` — Sucesso
- `201 Created` — Recurso criado
- `204 No Content` — Sucesso sem conteúdo
- `400 Bad Request` — Entrada inválida
- `401 Unauthorized` — Autenticação necessária
- `403 Forbidden` — Autorização negada
- `404 Not Found` — Recurso não encontrado
- `409 Conflict` — Conflito (ex: duplicado)
- `429 Too Many Requests` — Rate limit excedido
- `500 Internal Server Error` — Erro do servidor

### 5. Paginação

Query parameters:
- `page` — Número da página (default: 1)
- `limit` — Itens por página (default: 20, max: 100)
- `sort` — Campo para ordenação (ex: `created_at:desc`)

Response:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

---

## Autenticação e Autorização

### JWT (JSON Web Token)

**Header:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Payload:**
```json
{
  "sub": "user_id",
  "tenant_id": "tenant_id",
  "email": "user@example.com",
  "role": "radiologist",
  "iat": 1626541200,
  "exp": 1626627600,
  "iss": "voxel-hub",
  "aud": "voxel-hub-api"
}
```

**Validade:** 4 horas

### Refresh Token

**Endpoint:** `POST /auth/refresh`

**Request:**
```json
{
  "refresh_token": "refresh_token_value"
}
```

**Response:**
```json
{
  "access_token": "new_access_token",
  "refresh_token": "new_refresh_token",
  "expires_in": 14400
}
```

### Roles e Permissões

| Role | Permissões |
|------|-----------|
| admin | Todas as operações |
| radiologist | Ler estudos, criar/assinar laudos |
| technician | Criar estudos, gerenciar pacientes |
| manager | Gerenciar usuários, relatórios |
| viewer | Apenas leitura |

---

## Endpoints de Patient

### GET /api/v1/patients

**Descrição:** Listar pacientes

**Query Parameters:**
- `page` (integer, default: 1)
- `limit` (integer, default: 20, max: 100)
- `search` (string, opcional - busca por nome ou MRN)
- `status` (enum: active, inactive, deceased)

**Response:**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440020",
      "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
      "mrn": "MRN-2026-001234",
      "first_name": "João",
      "last_name": "Silva",
      "date_of_birth": "1980-05-15",
      "gender": "M",
      "status": "active",
      "created_at": "2026-06-01T08:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

**Status:** 200 OK

---

### GET /api/v1/patients/{id}

**Descrição:** Obter detalhes de um paciente

**Path Parameters:**
- `id` (uuid, required)

**Response:**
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
  "updated_at": "2026-07-17T14:22:00Z"
}
```

**Status:** 200 OK

**Erros:**
- 404 Not Found — Paciente não encontrado
- 403 Forbidden — Sem permissão para acessar

---

### POST /api/v1/patients

**Descrição:** Criar novo paciente

**Request:**
```json
{
  "mrn": "MRN-2026-001235",
  "first_name": "Maria",
  "last_name": "Santos",
  "date_of_birth": "1985-03-20",
  "gender": "F",
  "cpf": "98765432101",
  "email": "maria.santos@email.com",
  "phone": "+55 11 91234-5678",
  "address": "Av. Paulista, 1000",
  "city": "São Paulo",
  "state": "SP",
  "zip_code": "01311-100"
}
```

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440090",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "mrn": "MRN-2026-001235",
  "first_name": "Maria",
  "last_name": "Santos",
  "date_of_birth": "1985-03-20",
  "gender": "F",
  "status": "active",
  "created_at": "2026-07-17T15:00:00Z"
}
```

**Status:** 201 Created

**Erros:**
- 400 Bad Request — Dados inválidos
- 409 Conflict — MRN já existe

---

### PUT /api/v1/patients/{id}

**Descrição:** Atualizar paciente

**Request:** Mesmo que POST (todos os campos)

**Response:** Mesmo que GET /patients/{id}

**Status:** 200 OK

**Erros:**
- 400 Bad Request — Dados inválidos
- 404 Not Found — Paciente não encontrado
- 409 Conflict — MRN já existe

---

### DELETE /api/v1/patients/{id}

**Descrição:** Deletar paciente (soft delete)

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440090",
  "status": "inactive"
}
```

**Status:** 200 OK

**Erros:**
- 404 Not Found — Paciente não encontrado

---

## Endpoints de Study

### GET /api/v1/studies

**Descrição:** Listar estudos

**Query Parameters:**
- `page` (integer, default: 1)
- `limit` (integer, default: 20)
- `patient_id` (uuid, opcional)
- `status` (enum: pending, in_progress, completed, archived)
- `modality` (enum: CT, MR, CR, US, MG, DX)
- `date_from` (date, opcional)
- `date_to` (date, opcional)

**Response:**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440030",
      "patient_id": "550e8400-e29b-41d4-a716-446655440020",
      "study_uid": "1.2.840.113619.2.408.2.1.1.1.1.1",
      "accession_number": "ACC-2026-001234",
      "modality": "CT",
      "description": "Tomografia de Tórax com Contraste",
      "study_date": "2026-07-17",
      "status": "completed",
      "priority": "routine",
      "created_at": "2026-07-17T14:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 500,
    "pages": 25
  }
}
```

**Status:** 200 OK

---

### GET /api/v1/studies/{id}

**Descrição:** Obter detalhes de um estudo

**Response:**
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
  "created_at": "2026-07-17T14:00:00Z",
  "updated_at": "2026-07-17T14:45:00Z"
}
```

**Status:** 200 OK

---

### POST /api/v1/studies

**Descrição:** Criar novo estudo

**Request:**
```json
{
  "patient_id": "550e8400-e29b-41d4-a716-446655440020",
  "organization_id": "550e8400-e29b-41d4-a716-446655440010",
  "accession_number": "ACC-2026-001235",
  "modality": "MR",
  "description": "Ressonância Magnética de Crânio",
  "study_date": "2026-07-17",
  "study_time": "15:30:00",
  "priority": "urgent"
}
```

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440031",
  "patient_id": "550e8400-e29b-41d4-a716-446655440020",
  "organization_id": "550e8400-e29b-41d4-a716-446655440010",
  "accession_number": "ACC-2026-001235",
  "modality": "MR",
  "status": "pending",
  "created_at": "2026-07-17T15:00:00Z"
}
```

**Status:** 201 Created

---

### POST /api/v1/studies/{id}/assign

**Descrição:** Atribuir estudo a um radiologista

**Request:**
```json
{
  "radiologist_id": "550e8400-e29b-41d4-a716-446655440070"
}
```

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440030",
  "status": "assigned",
  "radiologist_id": "550e8400-e29b-41d4-a716-446655440070",
  "assigned_at": "2026-07-17T15:05:00Z"
}
```

**Status:** 200 OK

---

## Endpoints de Report

### GET /api/v1/reports

**Descrição:** Listar laudos

**Query Parameters:**
- `page` (integer, default: 1)
- `limit` (integer, default: 20)
- `study_id` (uuid, opcional)
- `status` (enum: draft, in_review, signed, archived)

**Response:**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440060",
      "study_id": "550e8400-e29b-41d4-a716-446655440030",
      "radiologist_id": "550e8400-e29b-41d4-a716-446655440070",
      "status": "signed",
      "title": "Tomografia de Tórax",
      "signed_at": "2026-07-17T15:30:00Z",
      "created_at": "2026-07-17T14:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 300,
    "pages": 15
  }
}
```

**Status:** 200 OK

---

### POST /api/v1/reports

**Descrição:** Criar novo laudo

**Request:**
```json
{
  "study_id": "550e8400-e29b-41d4-a716-446655440030",
  "title": "Tomografia de Tórax",
  "findings": "Presença de nódulo pulmonar de 8mm no lobo superior direito...",
  "impression": "Nódulo pulmonar suspeito. Recomenda-se seguimento.",
  "recommendations": "Tomografia de seguimento em 3 meses."
}
```

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440061",
  "study_id": "550e8400-e29b-41d4-a716-446655440030",
  "status": "draft",
  "title": "Tomografia de Tórax",
  "created_at": "2026-07-17T15:00:00Z"
}
```

**Status:** 201 Created

---

### POST /api/v1/reports/{id}/sign

**Descrição:** Assinar laudo digitalmente

**Request:**
```json
{
  "certificate": "-----BEGIN CERTIFICATE-----...",
  "signature": "signature_value"
}
```

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440061",
  "status": "signed",
  "signed_at": "2026-07-17T15:30:00Z",
  "signed_by": "550e8400-e29b-41d4-a716-446655440070"
}
```

**Status:** 200 OK

---

## Endpoints de User

### GET /api/v1/users

**Descrição:** Listar usuários

**Query Parameters:**
- `page` (integer, default: 1)
- `limit` (integer, default: 20)
- `role` (enum: admin, radiologist, technician, manager, viewer)
- `status` (enum: active, inactive, suspended)

**Response:**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440070",
      "email": "carlos.mendes@hospitalcentral.com.br",
      "first_name": "Carlos",
      "last_name": "Mendes",
      "role": "radiologist",
      "status": "active",
      "created_at": "2026-01-15T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 50,
    "pages": 3
  }
}
```

**Status:** 200 OK

---

### POST /api/v1/users

**Descrição:** Criar novo usuário

**Request:**
```json
{
  "email": "novo.usuario@hospitalcentral.com.br",
  "first_name": "Ana",
  "last_name": "Silva",
  "role": "radiologist",
  "password": "SecurePassword123!",
  "crm": "654321",
  "crm_state": "SP"
}
```

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440071",
  "email": "novo.usuario@hospitalcentral.com.br",
  "first_name": "Ana",
  "last_name": "Silva",
  "role": "radiologist",
  "status": "active",
  "created_at": "2026-07-17T15:00:00Z"
}
```

**Status:** 201 Created

---

## Endpoints de Organization

### GET /api/v1/organizations

**Descrição:** Listar organizações

**Response:**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440010",
      "name": "Hospital Central São Paulo",
      "type": "hospital",
      "cnpj": "12345678000195",
      "status": "active",
      "created_at": "2026-01-15T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 10,
    "pages": 1
  }
}
```

**Status:** 200 OK

---

## Códigos de Erro

### 400 Bad Request

```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Invalid input data",
    "details": {
      "field": "email",
      "reason": "Invalid email format"
    }
  },
  "trace_id": "550e8400-e29b-41d4-a716-446655440100"
}
```

### 401 Unauthorized

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required",
    "details": {
      "reason": "Invalid or expired token"
    }
  },
  "trace_id": "550e8400-e29b-41d4-a716-446655440101"
}
```

### 403 Forbidden

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "Access denied",
    "details": {
      "reason": "Insufficient permissions"
    }
  },
  "trace_id": "550e8400-e29b-41d4-a716-446655440102"
}
```

### 404 Not Found

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Resource not found",
    "details": {
      "resource": "Patient",
      "id": "550e8400-e29b-41d4-a716-446655440020"
    }
  },
  "trace_id": "550e8400-e29b-41d4-a716-446655440103"
}
```

### 409 Conflict

```json
{
  "error": {
    "code": "CONFLICT",
    "message": "Resource already exists",
    "details": {
      "field": "mrn",
      "value": "MRN-2026-001234"
    }
  },
  "trace_id": "550e8400-e29b-41d4-a716-446655440104"
}
```

### 429 Too Many Requests

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests",
    "details": {
      "limit": 100,
      "window": "1 minute",
      "retry_after": 30
    }
  },
  "trace_id": "550e8400-e29b-41d4-a716-446655440105"
}
```

### 500 Internal Server Error

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error",
    "details": {
      "reason": "Database connection failed"
    }
  },
  "trace_id": "550e8400-e29b-41d4-a716-446655440106"
}
```

---

## OpenAPI Specification

**PENDENTE DE DEFINIÇÃO:** Gerar OpenAPI 3.0 specification completo a partir dos endpoints documentados.

**Referência:** [OpenAPI 3.0 Specification](https://spec.openapis.org/oas/v3.0.0)

**Responsável:** Time de Arquitetura

**Prazo:** 2026-08-20

---

## Próximos Passos

### Imediato

- [ ] Validar endpoints com stakeholders
- [ ] Gerar OpenAPI 3.0 specification
- [ ] Gerar Swagger documentation

### Curto Prazo

- [ ] Implementar endpoints
- [ ] Implementar validação
- [ ] Implementar autenticação/autorização

### Médio Prazo

- [ ] Implementar rate limiting
- [ ] Implementar caching
- [ ] Implementar monitoring

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [001_CANONICAL_DATA_MODEL.md](./001_CANONICAL_DATA_MODEL.md) | [002_EVENT_CATALOG.md](./002_EVENT_CATALOG.md) | [ADR-003](../adr/ADR-003-module-communication.md)

> **Relacionado:** [004_WORKFLOW_SPECIFICATION.md](./004_WORKFLOW_SPECIFICATION.md) | [005_SECURITY_MODEL.md](./005_SECURITY_MODEL.md)
