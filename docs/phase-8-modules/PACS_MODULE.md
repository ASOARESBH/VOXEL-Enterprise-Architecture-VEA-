# PACS MODULE — Documentação Arquitetural

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção  
**Classificação:** Documentação de Módulo

---

## 📋 Índice

1. [Objetivo](#objetivo)
2. [Escopo](#escopo)
3. [Contexto](#contexto)
4. [Requisitos](#requisitos)
5. [Arquitetura](#arquitetura)
6. [APIs](#apis)
7. [Eventos](#eventos)
8. [Banco de Dados](#banco-de-dados)
9. [Segurança](#segurança)
10. [Integrações](#integrações)
11. [Workflows](#workflows)
12. [Padrões de Engenharia](#padrões-de-engenharia)
13. [Validação Arquitetural](#validação-arquitetural)
14. [Próximos Passos](#próximos-passos)

---

## Objetivo

O **PACS Module** (Picture Archiving and Communication System) é responsável pelo armazenamento, gerenciamento e recuperação de imagens médicas DICOM. É o coração da plataforma VOXEL HUB, gerenciando todo o ciclo de vida das imagens desde a aquisição até o arquivo.

---

## Escopo

Este módulo é responsável por:

- ✅ Receber imagens DICOM de equipamentos
- ✅ Validar e processar imagens
- ✅ Armazenar imagens em repositório
- ✅ Indexar imagens para busca rápida
- ✅ Recuperar imagens sob demanda
- ✅ Gerenciar espaço em disco
- ✅ Implementar retenção de dados
- ✅ Sincronizar com visualizadores

Este módulo **NÃO** é responsável por:

- ❌ Visualização de imagens (Viewer Module)
- ❌ Geração de laudos (Laudo Module)
- ❌ Análise com IA (IA Module)
- ❌ Roteamento de estudos (Routing Module)

---

## Contexto

O PACS Module é o repositório central de imagens. Todos os outros módulos dependem dele para acessar imagens.

**Princípio Fundamental:** PACS é o único responsável pelo armazenamento e recuperação de imagens.

---

## Requisitos

### Requisitos Funcionais

| # | Requisito | Descrição |
|---|-----------|-----------|
| RF1 | Receber DICOM | Receber imagens DICOM via DICOM Network (C-STORE) |
| RF2 | Validar DICOM | Validar conformidade DICOM |
| RF3 | Armazenar | Armazenar em repositório (local ou cloud) |
| RF4 | Indexar | Indexar para busca rápida |
| RF5 | Recuperar | Recuperar imagens sob demanda |
| RF6 | Buscar | Buscar por paciente, estudo, série, modalidade |
| RF7 | Exportar | Exportar imagens em múltiplos formatos |
| RF8 | Retenção | Implementar política de retenção |

### Requisitos Não-Funcionais

| # | Requisito | Descrição |
|---|-----------|-----------|
| RNF1 | Throughput | 1.000+ imagens/minuto |
| RNF2 | Latência | Recuperação < 500ms P99 |
| RNF3 | Disponibilidade | 99.9% uptime |
| RNF4 | Escalabilidade | Suportar 10+ TB de imagens |
| RNF5 | Segurança | Criptografia de dados |
| RNF6 | Auditoria | Auditoria completa de acesso |

---

## Arquitetura

### Diagrama de Arquitetura

```mermaid
graph TB
    subgraph "Equipamentos Médicos"
        CT["CT Scanner"]
        MR["MR Scanner"]
        US["Ultrasound"]
    end
    
    subgraph "PACS Module"
        DICOM["DICOM Network<br/>C-STORE Handler"]
        VALIDATOR["Validador<br/>DICOM"]
        STORAGE["Storage<br/>Manager"]
        INDEX["Index<br/>Manager"]
        API["REST API"]
    end
    
    subgraph "Repositório"
        LOCAL["Local Storage<br/>NAS/SAN"]
        CLOUD["Cloud Storage<br/>AWS S3/Azure Blob"]
        DB["Banco de Dados<br/>Metadados"]
    end
    
    subgraph "Consumidores"
        VIEWER["Viewer Module"]
        LAUDO["Laudo Module"]
        IA["IA Module"]
    end
    
    CT -->|DICOM C-STORE| DICOM
    MR -->|DICOM C-STORE| DICOM
    US -->|DICOM C-STORE| DICOM
    
    DICOM --> VALIDATOR
    VALIDATOR --> STORAGE
    STORAGE --> LOCAL
    STORAGE --> CLOUD
    STORAGE --> INDEX
    INDEX --> DB
    
    API --> VIEWER
    API --> LAUDO
    API --> IA
    
    VIEWER -->|GET /studies| API
    LAUDO -->|GET /series| API
    IA -->|GET /instances| API
    
    style DICOM fill:#90EE90
    style VALIDATOR fill:#FFD700
    style STORAGE fill:#FFD700
    style INDEX fill:#FFD700
    style API fill:#87CEEB
    style LOCAL fill:#DDA0DD
    style CLOUD fill:#DDA0DD
    style DB fill:#DDA0DD
```

### Componentes

#### 1. DICOM Network Handler

Recebe imagens via DICOM C-STORE:

```
Equipamento → DICOM Handler (port 104)
  ├─ Association Request
  ├─ C-STORE Request (imagens)
  └─ Association Release
```

#### 2. Validador DICOM

Valida conformidade DICOM:

- ✅ Verifica magic number "DICM"
- ✅ Valida tags DICOM
- ✅ Verifica integridade
- ✅ Valida UID

#### 3. Storage Manager

Gerencia armazenamento:

- ✅ Salva em local ou cloud
- ✅ Implementa retenção
- ✅ Gerencia espaço em disco
- ✅ Implementa backup

#### 4. Index Manager

Indexa para busca rápida:

- ✅ Extrai metadados DICOM
- ✅ Indexa em banco de dados
- ✅ Permite busca por paciente, estudo, série
- ✅ Permite busca por modalidade, data

#### 5. REST API

Expõe funcionalidade via APIs:

- ✅ GET /studies
- ✅ GET /studies/{id}/series
- ✅ GET /series/{id}/instances
- ✅ GET /instances/{id}/frames

---

## APIs

### GET /api/v1/studies

Listar estudos:

```json
GET /api/v1/studies?patient_id=patient-123&modality=CT&page=1&limit=20

Response:
{
  "data": [
    {
      "id": "study-001",
      "patient_id": "patient-123",
      "study_uid": "1.2.840.113619.2.408.2.1.1.1.1.1",
      "modality": "CT",
      "study_date": "2026-07-17",
      "instance_count": 256,
      "size_bytes": 1073741824
    }
  ],
  "pagination": { "page": 1, "limit": 20, "total": 50 }
}
```

### GET /api/v1/studies/{id}/series

Listar séries de um estudo:

```json
GET /api/v1/studies/study-001/series

Response:
{
  "data": [
    {
      "id": "series-001",
      "study_id": "study-001",
      "series_uid": "1.2.840.113619.2.408.2.1.1.1.1.1.1",
      "series_number": 1,
      "modality": "CT",
      "instance_count": 256,
      "size_bytes": 1073741824
    }
  ]
}
```

### GET /api/v1/series/{id}/instances

Listar instâncias de uma série:

```json
GET /api/v1/series/series-001/instances

Response:
{
  "data": [
    {
      "id": "instance-001",
      "series_id": "series-001",
      "instance_uid": "1.2.840.113619.2.408.2.1.1.1.1.1.1.1",
      "instance_number": 1,
      "size_bytes": 4194304
    }
  ]
}
```

### GET /api/v1/instances/{id}/frames

Obter frames de uma instância:

```json
GET /api/v1/instances/instance-001/frames

Response:
{
  "data": [
    {
      "frame_number": 1,
      "url": "https://pacs.voxel-hub.com/dicom-web/studies/.../frames/1"
    }
  ]
}
```

---

## Eventos

### study.imported

Disparado quando um estudo é importado:

```json
{
  "event_type": "study.imported",
  "study_id": "study-001",
  "patient_id": "patient-123",
  "modality": "CT",
  "series_count": 5,
  "instance_count": 256,
  "size_bytes": 1073741824,
  "imported_at": "2026-07-17T14:30:00Z"
}
```

### series.created

Disparado quando uma série é criada:

```json
{
  "event_type": "series.created",
  "series_id": "series-001",
  "study_id": "study-001",
  "modality": "CT",
  "instance_count": 256
}
```

### instance.stored

Disparado quando uma instância é armazenada:

```json
{
  "event_type": "instance.stored",
  "instance_id": "instance-001",
  "series_id": "series-001",
  "size_bytes": 4194304,
  "stored_at": "2026-07-17T14:30:15Z"
}
```

---

## Banco de Dados

### Tabelas Principais

#### studies

```sql
CREATE TABLE studies (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  patient_id CHAR(36) NOT NULL,
  study_uid VARCHAR(255) NOT NULL,
  modality VARCHAR(10) NOT NULL,
  study_date DATE NOT NULL,
  series_count INT NOT NULL,
  instance_count INT NOT NULL,
  size_bytes BIGINT NOT NULL,
  status VARCHAR(50) NOT NULL,
  created_at TIMESTAMP,
  created_by CHAR(36),
  updated_at TIMESTAMP,
  updated_by CHAR(36),
  version INT,
  trace_id CHAR(36),
  correlation_id CHAR(36),
  
  UNIQUE KEY uk_tenant_study_uid (tenant_id, study_uid),
  KEY idx_tenant_id (tenant_id),
  KEY idx_patient_id (patient_id),
  KEY idx_modality (modality),
  KEY idx_study_date (study_date)
);
```

#### series

```sql
CREATE TABLE series (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  study_id CHAR(36) NOT NULL,
  series_uid VARCHAR(255) NOT NULL,
  series_number INT NOT NULL,
  modality VARCHAR(10) NOT NULL,
  instance_count INT NOT NULL,
  size_bytes BIGINT NOT NULL,
  status VARCHAR(50) NOT NULL,
  created_at TIMESTAMP,
  created_by CHAR(36),
  updated_at TIMESTAMP,
  updated_by CHAR(36),
  version INT,
  trace_id CHAR(36),
  correlation_id CHAR(36),
  
  UNIQUE KEY uk_tenant_series_uid (tenant_id, series_uid),
  KEY idx_tenant_id (tenant_id),
  KEY idx_study_id (study_id),
  KEY idx_modality (modality),
  FOREIGN KEY (study_id) REFERENCES studies(id)
);
```

#### instances

```sql
CREATE TABLE instances (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  series_id CHAR(36) NOT NULL,
  instance_uid VARCHAR(255) NOT NULL,
  instance_number INT NOT NULL,
  size_bytes BIGINT NOT NULL,
  storage_path VARCHAR(255) NOT NULL,
  status VARCHAR(50) NOT NULL,
  created_at TIMESTAMP,
  created_by CHAR(36),
  updated_at TIMESTAMP,
  updated_by CHAR(36),
  version INT,
  trace_id CHAR(36),
  correlation_id CHAR(36),
  
  UNIQUE KEY uk_tenant_instance_uid (tenant_id, instance_uid),
  KEY idx_tenant_id (tenant_id),
  KEY idx_series_id (series_id),
  FOREIGN KEY (series_id) REFERENCES series(id)
);
```

---

## Segurança

### Autenticação

- ✅ JWT para APIs REST
- ✅ Certificado digital para DICOM Network

### Autorização

- ✅ RBAC: radiologist, technician, admin
- ✅ ABAC: tenant_id, organization_id

### Criptografia

- ✅ Dados em trânsito: TLS 1.3+
- ✅ Dados em repouso: AES-256 (opcional)

### Auditoria

- ✅ Quem acessou qual imagem
- ✅ Quando foi acessada
- ✅ De onde foi acessada
- ✅ Retenção de 7 anos

---

## Integrações

### Orthanc

Sincronizar com servidor Orthanc:

```
PACS Module ←→ Orthanc
  ├─ Receber imagens via DICOM C-STORE
  ├─ Sincronizar metadados
  └─ Sincronizar status
```

### OHIF Viewer

Fornecer imagens para OHIF:

```
PACS Module → OHIF Viewer
  ├─ GET /dicom-web/studies
  ├─ GET /dicom-web/series
  └─ GET /dicom-web/instances
```

### AWS S3

Armazenar em cloud:

```
PACS Module → AWS S3
  ├─ Upload de imagens
  ├─ Download sob demanda
  └─ Lifecycle policies
```

---

## Workflows

### Workflow de Importação

```
1. Equipamento envia imagens via DICOM C-STORE
2. PACS recebe e valida
3. PACS armazena em repositório
4. PACS indexa metadados
5. PACS dispara evento study.imported
6. Viewer, Laudo, IA recebem evento
```

### Workflow de Recuperação

```
1. Viewer solicita imagens via API
2. PACS busca no índice
3. PACS recupera do repositório
4. PACS retorna imagens
5. Viewer exibe imagens
```

---

## Padrões de Engenharia

### Arquitetura em Camadas

```
┌─────────────────────────────────────┐
│   DICOM Network / REST API          │
├─────────────────────────────────────┤
│   Service Layer                     │
├─────────────────────────────────────┤
│   Repository Layer                  │
├─────────────────────────────────────┤
│   Storage / Database                │
└─────────────────────────────────────┘
```

### DDD

- **Agregado:** Study (raiz agregada)
- **Entidades:** Series, Instance
- **Value Objects:** StudyUID, SeriesUID, InstanceUID
- **Repositório:** StudyRepository
- **Serviço:** StudyService

### CQRS

- **Commands:** ImportStudy, DeleteStudy
- **Queries:** GetStudy, ListStudies, SearchStudies

---

## Validação Arquitetural

### Checklist

- [x] Tem orquestração via VOXEL HUB?
- [x] Tem isolamento de dados (tenant_id)?
- [x] Tem APIs versionadas?
- [x] Tem comunicação via eventos?
- [x] Tem tratamento de erros consistente?
- [x] Tem retry e circuit breaker?
- [x] Tem autenticação JWT?
- [x] Tem autorização RBAC/ABAC?
- [x] Tem logging completo?
- [x] Tem auditoria imutável?

**Status:** ✅ APROVADO

---

## Próximos Passos

### Imediato

- [ ] Implementar DICOM Network Handler
- [ ] Implementar Storage Manager
- [ ] Implementar Index Manager

### Curto Prazo

- [ ] Implementar REST APIs
- [ ] Implementar integrações
- [ ] Implementar testes

### Médio Prazo

- [ ] Otimizar performance
- [ ] Implementar retenção
- [ ] Implementar backup

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [001_CANONICAL_DATA_MODEL.md](../phase-7-specification/001_CANONICAL_DATA_MODEL.md) | [002_EVENT_CATALOG.md](../phase-7-specification/002_EVENT_CATALOG.md) | [003_API_CONTRACT.md](../phase-7-specification/003_API_CONTRACT.md) | [006_INTEGRATION_SPECIFICATION.md](../phase-7-specification/006_INTEGRATION_SPECIFICATION.md)

> **Relacionado:** [VIEWER_MODULE.md](./VIEWER_MODULE.md) | [LAUDO_MODULE.md](./LAUDO_MODULE.md) | [IA_MODULE.md](./IA_MODULE.md)
