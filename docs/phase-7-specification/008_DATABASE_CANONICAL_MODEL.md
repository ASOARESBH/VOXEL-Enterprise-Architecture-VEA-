# 008 - MODELO CANÔNICO DE BANCO DE DADOS

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção  
**Classificação:** Especificação de Implementação

---

## 📋 Índice

1. [Objetivo](#objetivo)
2. [Escopo](#escopo)
3. [Princípios](#princípios)
4. [Padrão de Colunas](#padrão-de-colunas)
5. [Padrão de Índices](#padrão-de-índices)
6. [Padrão de Relacionamentos](#padrão-de-relacionamentos)
7. [Padrão de Versionamento](#padrão-de-versionamento)
8. [Padrão de Auditoria](#padrão-de-auditoria)
9. [Padrão de Particionamento](#padrão-de-particionamento)
10. [Próximos Passos](#próximos-passos)

---

## Objetivo

Definir o padrão canônico de banco de dados para toda a plataforma VOXEL HUB, garantindo consistência, rastreabilidade, performance e conformidade regulatória em todas as tabelas.

---

## Escopo

Este documento especifica:

- Padrão de colunas obrigatórias
- Padrão de índices
- Padrão de relacionamentos
- Padrão de versionamento
- Padrão de auditoria
- Padrão de particionamento

---

## Princípios

### 1. Nunca Banco Compartilhado

- Cada tenant tem seu próprio schema lógico
- Isolamento via `tenant_id` em todas as tabelas
- Validação de tenant em cada query

### 2. Todas as Tabelas Seguem Padrão

- Mesmas colunas obrigatórias
- Mesmos índices
- Mesma auditoria

### 3. Rastreabilidade Completa

- Quem criou? (`created_by`)
- Quando criou? (`created_at`)
- Quem alterou? (`updated_by`)
- Quando alterou? (`updated_at`)
- Qual versão? (`version`)

### 4. Conformidade Regulatória

- Auditoria imutável
- Criptografia de dados sensíveis
- Retenção de dados

---

## Padrão de Colunas

### Colunas Obrigatórias

Toda tabela DEVE ter:

```sql
CREATE TABLE exemplo (
  -- Identificação
  id CHAR(36) NOT NULL PRIMARY KEY COMMENT 'UUID v4',
  tenant_id CHAR(36) NOT NULL COMMENT 'Tenant (multi-tenancy)',
  
  -- Rastreabilidade
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'Data de criação',
  created_by CHAR(36) NOT NULL COMMENT 'Usuário que criou',
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'Data de atualização',
  updated_by CHAR(36) NOT NULL COMMENT 'Usuário que atualizou',
  
  -- Versionamento
  version INT NOT NULL DEFAULT 1 COMMENT 'Versão do registro',
  
  -- Status
  status VARCHAR(50) NOT NULL DEFAULT 'active' COMMENT 'Status (active, inactive, deleted)',
  
  -- Rastreamento Distribuído
  trace_id CHAR(36) NOT NULL COMMENT 'Trace ID para rastreamento distribuído',
  correlation_id CHAR(36) NOT NULL COMMENT 'Correlation ID para correlacionar operações',
  
  -- Índices
  KEY idx_tenant_id (tenant_id),
  KEY idx_created_at (created_at),
  KEY idx_status (status),
  KEY idx_trace_id (trace_id),
  KEY idx_correlation_id (correlation_id)
);
```

### Tipos de Dados

| Tipo | Uso | Exemplo |
|------|-----|---------|
| `CHAR(36)` | UUID | id, tenant_id, user_id |
| `VARCHAR(255)` | Texto curto | name, email |
| `TEXT` | Texto longo | description, findings |
| `LONGTEXT` | Texto muito longo | report_content, json_data |
| `INT` | Números inteiros | version, count |
| `DECIMAL(10,2)` | Números decimais | price, score |
| `TIMESTAMP` | Data e hora | created_at, updated_at |
| `DATE` | Data | birth_date, study_date |
| `BOOLEAN` | Booleano | is_active, is_verified |
| `JSON` | JSON | metadata, configuration |
| `ENUM` | Enumeração | status, gender |
| `BLOB` | Dados binários | image_data, file_content |

---

## Padrão de Índices

### Índices Obrigatórios

Toda tabela DEVE ter:

```sql
-- Índice de tenant (isolamento multi-tenant)
KEY idx_tenant_id (tenant_id)

-- Índice de status (filtros comuns)
KEY idx_status (status)

-- Índice de timestamps (ordenação comum)
KEY idx_created_at (created_at)
KEY idx_updated_at (updated_at)

-- Índice de rastreamento (debugging)
KEY idx_trace_id (trace_id)
KEY idx_correlation_id (correlation_id)
```

### Índices Compostos

Para queries comuns:

```sql
-- Exemplo: buscar estudos ativos de um tenant
KEY idx_tenant_status_created (tenant_id, status, created_at)

-- Exemplo: buscar pacientes de um tenant
KEY idx_tenant_created (tenant_id, created_at)
```

### Regras de Índices

- Máximo 5 índices por tabela
- Índices compostos com no máximo 3 colunas
- Revisar índices a cada 6 meses
- Remover índices não utilizados

---

## Padrão de Relacionamentos

### Foreign Keys

```sql
-- Exemplo: tabela de estudos
CREATE TABLE studies (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  patient_id CHAR(36) NOT NULL,
  organization_id CHAR(36) NOT NULL,
  created_at TIMESTAMP,
  created_by CHAR(36),
  updated_at TIMESTAMP,
  updated_by CHAR(36),
  version INT,
  status VARCHAR(50),
  trace_id CHAR(36),
  correlation_id CHAR(36),
  
  -- Foreign keys
  CONSTRAINT fk_studies_tenant FOREIGN KEY (tenant_id) REFERENCES tenants(id),
  CONSTRAINT fk_studies_patient FOREIGN KEY (patient_id) REFERENCES patients(id),
  CONSTRAINT fk_studies_organization FOREIGN KEY (organization_id) REFERENCES organizations(id),
  
  -- Índices
  KEY idx_tenant_id (tenant_id),
  KEY idx_patient_id (patient_id),
  KEY idx_organization_id (organization_id),
  KEY idx_status (status)
);
```

### Validação de Tenant

Toda query DEVE validar tenant:

```sql
-- ✅ CORRETO
SELECT * FROM studies 
WHERE tenant_id = ? AND id = ?

-- ❌ INCORRETO
SELECT * FROM studies 
WHERE id = ?
```

---

## Padrão de Versionamento

### Versionamento Otimista

```sql
-- Atualizar com versionamento otimista
UPDATE studies 
SET 
  status = 'completed',
  updated_at = NOW(),
  updated_by = ?,
  version = version + 1
WHERE 
  id = ? 
  AND tenant_id = ?
  AND version = ?

-- Se nenhuma linha foi afetada, houve conflito
IF affected_rows == 0 THEN
  THROW ConcurrencyException
END IF
```

### Histórico de Versões

```sql
-- Tabela de histórico
CREATE TABLE studies_history (
  id CHAR(36),
  tenant_id CHAR(36),
  version INT,
  status VARCHAR(50),
  changed_at TIMESTAMP,
  changed_by CHAR(36),
  change_type VARCHAR(50), -- 'CREATE', 'UPDATE', 'DELETE'
  old_values JSON,
  new_values JSON,
  
  PRIMARY KEY (id, version),
  KEY idx_tenant_id (tenant_id),
  KEY idx_changed_at (changed_at)
);
```

---

## Padrão de Auditoria

### Tabela de Auditoria

```sql
CREATE TABLE audit_logs (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  user_id CHAR(36) NOT NULL,
  action VARCHAR(50) NOT NULL, -- 'CREATE', 'UPDATE', 'DELETE', 'SIGN'
  entity_type VARCHAR(50) NOT NULL, -- 'Patient', 'Study', 'Report'
  entity_id CHAR(36) NOT NULL,
  old_values JSON,
  new_values JSON,
  ip_address VARCHAR(45),
  user_agent TEXT,
  status VARCHAR(50), -- 'success', 'failure'
  error_message TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  trace_id CHAR(36),
  correlation_id CHAR(36),
  
  KEY idx_tenant_id (tenant_id),
  KEY idx_user_id (user_id),
  KEY idx_entity_type_id (entity_type, entity_id),
  KEY idx_created_at (created_at),
  KEY idx_trace_id (trace_id)
);
```

### Auditoria Imutável

- Nenhum UPDATE/DELETE em audit_logs
- Apenas INSERT
- Retenção mínima de 7 anos
- Criptografia de dados sensíveis

---

## Padrão de Particionamento

### Particionamento por Tenant

Para tabelas grandes:

```sql
CREATE TABLE studies (
  id CHAR(36),
  tenant_id CHAR(36),
  ...
) PARTITION BY HASH(UNHEX(tenant_id)) PARTITIONS 256;
```

### Particionamento por Data

Para tabelas de auditoria:

```sql
CREATE TABLE audit_logs (
  id CHAR(36),
  created_at TIMESTAMP,
  ...
) PARTITION BY RANGE (YEAR(created_at)) (
  PARTITION p2024 VALUES LESS THAN (2025),
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

---

## Exemplo Completo

```sql
CREATE TABLE patients (
  -- Identificação
  id CHAR(36) NOT NULL PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  
  -- Dados
  mrn VARCHAR(50) NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  date_of_birth DATE NOT NULL,
  gender ENUM('M', 'F', 'O') NOT NULL,
  cpf VARCHAR(14),
  email VARCHAR(255),
  phone VARCHAR(20),
  
  -- Endereço
  address VARCHAR(255),
  city VARCHAR(100),
  state VARCHAR(2),
  zip_code VARCHAR(10),
  
  -- Rastreabilidade
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  created_by CHAR(36) NOT NULL,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  updated_by CHAR(36) NOT NULL,
  
  -- Versionamento
  version INT NOT NULL DEFAULT 1,
  
  -- Status
  status VARCHAR(50) NOT NULL DEFAULT 'active',
  
  -- Rastreamento Distribuído
  trace_id CHAR(36) NOT NULL,
  correlation_id CHAR(36) NOT NULL,
  
  -- Índices
  UNIQUE KEY uk_tenant_mrn (tenant_id, mrn),
  KEY idx_tenant_id (tenant_id),
  KEY idx_status (status),
  KEY idx_created_at (created_at),
  KEY idx_trace_id (trace_id),
  KEY idx_correlation_id (correlation_id),
  
  -- Foreign keys
  CONSTRAINT fk_patients_tenant FOREIGN KEY (tenant_id) REFERENCES tenants(id)
);
```

---

## Próximos Passos

### Imediato

- [ ] Aplicar padrão a todas as tabelas existentes
- [ ] Criar migrations para conformidade
- [ ] Validar índices

### Curto Prazo

- [ ] Implementar auditoria completa
- [ ] Implementar versionamento otimista
- [ ] Implementar particionamento

### Médio Prazo

- [ ] Otimizar performance
- [ ] Revisar índices
- [ ] Arquivar dados antigos

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [001_CANONICAL_DATA_MODEL.md](./001_CANONICAL_DATA_MODEL.md)

> **Relacionado:** [009_ENGINEERING_STANDARDS.md](./009_ENGINEERING_STANDARDS.md)
