# ADR-004: Multi-Tenancy por Design

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** ✅ Aprovado  
**Referência Constitucional:** Princípio #7 - Multi-Tenancy por Design

---

## 📋 Índice

1. [Objetivo](#objetivo)
2. [Escopo](#escopo)
3. [Contexto](#contexto)
4. [Problema](#problema)
5. [Alternativas Consideradas](#alternativas-consideradas)
6. [Decisão Adotada](#decisão-adotada)
7. [Arquitetura](#arquitetura)
8. [Diagramas](#diagramas)
9. [Casos de Uso](#casos-de-uso)
10. [Regras de Negócio](#regras-de-negócio)
11. [Dependências](#dependências)
12. [Riscos e Mitigação](#riscos-e-mitigação)
13. [Consequências](#consequências)
14. [Próximos Passos](#próximos-passos)
15. [Referências](#referências)

---

## Objetivo

Definir que **todo módulo é multi-tenant por design**, garantindo isolamento de dados, segurança e escalabilidade desde a arquitetura até a implementação.

---

## Escopo

Este ADR aplica-se a:

- Design de banco de dados
- Filtragem de dados por tenant
- Isolamento de cache
- Isolamento de logs
- Isolamento de eventos
- Controle de acesso

Este ADR **não** cobre:

- Políticas de negócio específicas de tenant
- Preços por tenant
- Customizações por tenant
- Relatórios específicos de tenant

---

## Contexto

A plataforma VOXEL HUB serve múltiplos clientes (tenants) de forma simultânea:

- **Clínicas de radiologia**
- **Hospitais**
- **Centros de diagnóstico**
- **Consultórios**

Cada tenant tem seus próprios:

- Dados de pacientes
- Estudos de imagem
- Laudos
- Médicos
- Usuários
- Configurações

Isolamento de dados é crítico por:

- **Conformidade regulatória** (LGPD, HIPAA)
- **Segurança** (evitar vazamento de dados)
- **Privacidade** (proteção de dados de pacientes)
- **Escalabilidade** (sharding por tenant)

---

## Problema

Como garantir que dados de diferentes tenants sejam completamente isolados em uma arquitetura compartilhada, sem criar brechas de segurança?

### Requisitos

- **Isolamento de Dados**: Dados de um tenant não são visíveis para outro
- **Isolamento de Acesso**: Usuários de um tenant não acessam dados de outro
- **Isolamento de Processamento**: Processamento de um tenant não afeta outro
- **Escalabilidade**: Suporta crescimento de tenants
- **Conformidade**: Atende regulamentações de proteção de dados
- **Auditoria**: Todas as operações são auditadas por tenant
- **Performance**: Sem degradação de performance

---

## Alternativas Consideradas

### Alternativa 1: Banco de Dados Separado por Tenant

Cada tenant tem seu próprio banco de dados.

**Vantagens:**
- Isolamento total
- Escalabilidade máxima
- Conformidade regulatória fácil

**Desvantagens:**
- Custo operacional alto
- Complexidade de gerenciamento
- Difícil manter consistência
- Difícil fazer backup

**Recomendação:** ❌ Rejeitada (custo muito alto)

---

### Alternativa 2: Banco de Dados Compartilhado sem Isolamento

Todos os tenants compartilham mesmo banco de dados sem isolamento.

**Vantagens:**
- Simplicidade
- Custo baixo

**Desvantagens:**
- Brechas de segurança
- Risco de vazamento de dados
- Não atende conformidade
- Difícil debugar problemas de isolamento

**Recomendação:** ❌ Rejeitada (segurança inadequada)

---

### Alternativa 3: Isolamento Lógico por Tenant

Todos os tenants compartilham banco de dados, mas dados são isolados logicamente através de coluna tenant_id.

**Vantagens:**
- Custo operacional baixo
- Escalabilidade boa
- Isolamento adequado se bem implementado
- Conformidade regulatória possível

**Desvantagens:**
- Requer disciplina em implementação
- Risco de bugs de isolamento
- Requer validação rigorosa

**Recomendação:** ✅ Adotada

---

### Alternativa 4: Isolamento Híbrido

Banco de dados compartilhado para dados não sensíveis, banco separado para dados sensíveis.

**Vantagens:**
- Flexibilidade
- Custo otimizado
- Segurança aumentada

**Desvantagens:**
- Complexidade aumentada
- Difícil manter consistência
- Requer expertise

**Recomendação:** 🟡 Considerada (para futuro)

---

## Decisão Adotada

**Isolamento lógico por tenant será implementado** em todas as camadas:

1. **Banco de Dados**: Coluna tenant_id em todas as tabelas
2. **Aplicação**: Filtro de tenant em todas as queries
3. **Cache**: Isolamento de cache por tenant
4. **Logs**: Isolamento de logs por tenant
5. **Eventos**: Isolamento de eventos por tenant
6. **Acesso**: Validação de tenant em todas as operações

### Princípios

- **Tenant ID em Tudo**: Toda tabela tem coluna tenant_id
- **Filtro Obrigatório**: Toda query filtra por tenant_id
- **Validação em Camadas**: Validação em aplicação e banco
- **Auditoria por Tenant**: Logs registram tenant
- **Isolamento de Cache**: Cache separado por tenant
- **Isolamento de Eventos**: Eventos filtrados por tenant

---

## Arquitetura

### Estrutura de Banco de Dados

```sql
-- Exemplo: Tabela de Estudos
CREATE TABLE studies (
    id BIGINT PRIMARY KEY,
    tenant_id INT NOT NULL,
    patient_id VARCHAR(100) NOT NULL,
    study_date TIMESTAMP NOT NULL,
    modality VARCHAR(10) NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL,
    
    -- Índices para isolamento
    INDEX idx_tenant_id (tenant_id),
    INDEX idx_tenant_patient (tenant_id, patient_id),
    INDEX idx_tenant_date (tenant_id, study_date),
    
    -- Constraint de isolamento
    CONSTRAINT fk_tenant FOREIGN KEY (tenant_id) 
        REFERENCES tenants(id)
);

-- Exemplo: Tabela de Audit Logs
CREATE TABLE audit_logs (
    id BIGINT PRIMARY KEY,
    tenant_id INT NOT NULL,
    user_id INT NOT NULL,
    action VARCHAR(100) NOT NULL,
    entity VARCHAR(100) NOT NULL,
    entity_id BIGINT NOT NULL,
    details JSON,
    created_at TIMESTAMP NOT NULL,
    
    -- Índices para isolamento
    INDEX idx_tenant_id (tenant_id),
    INDEX idx_tenant_user (tenant_id, user_id),
    INDEX idx_tenant_date (tenant_id, created_at),
    
    -- Constraint de isolamento
    CONSTRAINT fk_tenant FOREIGN KEY (tenant_id) 
        REFERENCES tenants(id)
);
```

### Fluxo de Isolamento

```
1. Cliente envia requisição
   GET /api/v1/studies/{id}
   Headers: Authorization: Bearer {token}

2. VOXEL HUB extrai tenant_id do token
   tenant_id = 123

3. VOXEL HUB roteia para módulo
   GET /studies/{id}?tenant_id=123
   Headers: X-Tenant-ID: 123

4. Módulo valida tenant_id
   if (request.tenant_id != token.tenant_id) {
       return 403 Forbidden
   }

5. Módulo executa query com filtro
   SELECT * FROM studies 
   WHERE id = {id} AND tenant_id = 123

6. Banco de dados retorna dados
   (apenas dados do tenant 123)

7. Módulo retorna resposta
   (dados do tenant 123)

8. VOXEL HUB retorna para cliente
   (dados do tenant 123)
```

### Componentes de Isolamento

```
┌─────────────────────────────────────────┐
│         VOXEL HUB (Orquestrador)        │
│  ┌─────────────────────────────────┐    │
│  │ Tenant Extraction               │    │
│  │ - Extrai tenant_id do token     │    │
│  │ - Propaga em headers            │    │
│  └─────────────────────────────────┘    │
│  ┌─────────────────────────────────┐    │
│  │ Tenant Validation               │    │
│  │ - Valida tenant_id em requisição│    │
│  │ - Rejeita requisições inválidas │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│         Módulo (ex: PACS Module)        │
│  ┌─────────────────────────────────┐    │
│  │ Tenant Validation               │    │
│  │ - Valida tenant_id em requisição│    │
│  │ - Rejeita requisições inválidas │    │
│  └─────────────────────────────────┘    │
│  ┌─────────────────────────────────┐    │
│  │ Query Filter                    │    │
│  │ - Adiciona WHERE tenant_id = ?  │    │
│  │ - Garante isolamento em query   │    │
│  └─────────────────────────────────┘    │
│  ┌─────────────────────────────────┐    │
│  │ Cache Isolation                 │    │
│  │ - Isolamento de cache por tenant│    │
│  │ - Chave de cache inclui tenant  │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│      Banco de Dados (Compartilhado)     │
│  ┌─────────────────────────────────┐    │
│  │ Índices por Tenant              │    │
│  │ - idx_tenant_id                 │    │
│  │ - idx_tenant_patient            │    │
│  │ - idx_tenant_date               │    │
│  └─────────────────────────────────┘    │
│  ┌─────────────────────────────────┐    │
│  │ Constraints de Isolamento       │    │
│  │ - Foreign key para tenants      │    │
│  │ - Check constraints             │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

---

## Diagramas

### Diagrama de Isolamento de Dados

```mermaid
graph TB
    subgraph "Banco de Dados Compartilhado"
        T1["Tenant 1<br/>- Estudos<br/>- Médicos<br/>- Laudos"]
        T2["Tenant 2<br/>- Estudos<br/>- Médicos<br/>- Laudos"]
        T3["Tenant 3<br/>- Estudos<br/>- Médicos<br/>- Laudos"]
    end
    
    subgraph "Aplicação"
        M1["Módulo 1<br/>tenant_id = 1"]
        M2["Módulo 2<br/>tenant_id = 2"]
        M3["Módulo 3<br/>tenant_id = 3"]
    end
    
    M1 -->|Filtra por tenant_id=1| T1
    M2 -->|Filtra por tenant_id=2| T2
    M3 -->|Filtra por tenant_id=3| T3
    
    style T1 fill:#90EE90
    style T2 fill:#FFD700
    style T3 fill:#FF6B6B
```

### Diagrama de Sequência: Isolamento

```mermaid
sequenceDiagram
    participant Client1 as Cliente Tenant 1
    participant Client2 as Cliente Tenant 2
    participant VH as VOXEL HUB
    participant Module as Módulo
    participant DB as Banco de Dados

    Client1->>VH: GET /studies (token tenant 1)
    VH->>VH: Extrair tenant_id = 1
    VH->>Module: GET /studies?tenant_id=1
    Module->>Module: Validar tenant_id = 1
    Module->>DB: SELECT * FROM studies<br/>WHERE tenant_id = 1
    DB-->>Module: Dados do tenant 1
    Module-->>VH: Resposta
    VH-->>Client1: Dados do tenant 1

    Client2->>VH: GET /studies (token tenant 2)
    VH->>VH: Extrair tenant_id = 2
    VH->>Module: GET /studies?tenant_id=2
    Module->>Module: Validar tenant_id = 2
    Module->>DB: SELECT * FROM studies<br/>WHERE tenant_id = 2
    DB-->>Module: Dados do tenant 2
    Module-->>VH: Resposta
    VH-->>Client2: Dados do tenant 2
```

### Diagrama de Camadas de Isolamento

```mermaid
graph TB
    subgraph "Camada 1: Extração"
        E["Token JWT<br/>↓<br/>Extrai tenant_id"]
    end
    
    subgraph "Camada 2: Validação"
        V["Valida tenant_id<br/>↓<br/>Rejeita se inválido"]
    end
    
    subgraph "Camada 3: Propagação"
        P["Propaga tenant_id<br/>↓<br/>Em headers e queries"]
    end
    
    subgraph "Camada 4: Filtragem"
        F["Filtra dados<br/>↓<br/>WHERE tenant_id = ?"]
    end
    
    subgraph "Camada 5: Isolamento"
        I["Isolamento de cache<br/>↓<br/>Chave inclui tenant"]
    end
    
    E --> V --> P --> F --> I
```

---

## Casos de Uso

### Caso de Uso 1: Consultar Dados de Tenant

**Ator:** Usuário do Tenant 1  
**Fluxo:**

1. Usuário envia requisição com token
2. VOXEL HUB extrai tenant_id = 1 do token
3. VOXEL HUB roteia para módulo com tenant_id = 1
4. Módulo valida tenant_id
5. Módulo executa query com WHERE tenant_id = 1
6. Banco retorna apenas dados do tenant 1
7. Usuário recebe dados do tenant 1

**Pós-condição:** Isolamento garantido

---

### Caso de Uso 2: Tentativa de Acesso Cruzado

**Ator:** Usuário do Tenant 1 tentando acessar dados do Tenant 2  
**Fluxo:**

1. Usuário envia requisição com token (tenant 1)
2. VOXEL HUB extrai tenant_id = 1
3. Usuário tenta acessar recurso do tenant 2
4. Módulo valida tenant_id
5. Módulo detecta mismatch (1 != 2)
6. Módulo retorna 403 Forbidden
7. Requisição é auditada

**Pós-condição:** Acesso negado, tentativa auditada

---

### Caso de Uso 3: Escalar para Novo Tenant

**Ator:** Arquiteto  
**Fluxo:**

1. Novo tenant é criado
2. Novo tenant_id é gerado
3. Dados do novo tenant são isolados automaticamente
4. Índices de banco garantem performance
5. Cache é isolado por tenant
6. Logs são isolados por tenant

**Pós-condição:** Novo tenant escalado sem impacto

---

## Regras de Negócio

| # | Regra | Descrição |
|---|-------|-----------|
| RN1 | Tenant ID Obrigatório | Toda tabela tem coluna tenant_id |
| RN2 | Filtro Obrigatório | Toda query filtra por tenant_id |
| RN3 | Validação em Camadas | Validação em aplicação E banco |
| RN4 | Isolamento de Cache | Cache separado por tenant |
| RN5 | Isolamento de Logs | Logs registram tenant |
| RN6 | Isolamento de Eventos | Eventos filtrados por tenant |
| RN7 | Índices Obrigatórios | Índices em tenant_id em todas as tabelas |
| RN8 | Constraints | Foreign keys garantem integridade |
| RN9 | Auditoria | Todas as operações auditadas por tenant |
| RN10 | Validação de Acesso | Acesso validado contra tenant do usuário |

---

## Dependências

### Dependências Internas

- **Constituição da Plataforma** (000_PLATFORM_PRINCIPLES.md)
- **ADR-001**: Arquitetura de Orquestração Centralizada
- **ADR-002**: Modelo Canônico de Dados
- **ADR-005**: Auditoria e Rastreabilidade Obrigatórias

### Dependências Externas

- **Banco de Dados**: Suporte a índices e constraints
- **Cache**: Isolamento por chave
- **Message Broker**: Filtragem por tenant

---

## Riscos e Mitigação

| # | Risco | Probabilidade | Impacto | Mitigação |
|---|-------|---------------|--------|-----------|
| R1 | Query sem filtro de tenant | Média | Crítico | Testes, code review, linting |
| R2 | Cache compartilhado entre tenants | Baixa | Crítico | Testes, validação de chave |
| R3 | Vazamento de dados | Baixa | Crítico | Auditoria, testes de segurança |
| R4 | Performance degradada | Média | Alto | Índices, sharding, cache |
| R5 | Bugs de isolamento | Média | Alto | Testes, code review, QA |
| R6 | Escalabilidade limitada | Baixa | Médio | Sharding, replicação |

---

## Consequências

### Positivas

- ✅ **Segurança**: Dados isolados entre tenants
- ✅ **Conformidade**: Atende regulamentações (LGPD, HIPAA)
- ✅ **Escalabilidade**: Suporta crescimento de tenants
- ✅ **Auditoria**: Rastreabilidade por tenant
- ✅ **Performance**: Índices otimizam queries
- ✅ **Privacidade**: Proteção de dados de pacientes

### Negativas

- ❌ **Complexidade**: Requer disciplina em implementação
- ❌ **Overhead**: Overhead de validação
- ❌ **Risco**: Risco de bugs de isolamento
- ❌ **Debugging**: Mais difícil debugar problemas

### Mitigações

- Testes rigorosos
- Code review
- Linting automático
- Testes de segurança
- Documentação clara

---

## Próximos Passos

### Imediato (Semana 1-2)

- [ ] Adicionar tenant_id a todas as tabelas
- [ ] Criar índices de tenant
- [ ] Implementar filtro de tenant em queries
- [ ] Implementar validação de tenant

### Curto Prazo (Mês 1)

- [ ] Implementar isolamento de cache
- [ ] Implementar isolamento de logs
- [ ] Testes de isolamento
- [ ] Testes de segurança

### Médio Prazo (Trimestre 1)

- [ ] Implementar isolamento de eventos
- [ ] Testes de conformidade
- [ ] Documentação completa
- [ ] Treinamento de equipes

### Longo Prazo (Ano 1)

- [ ] Otimizações de performance
- [ ] Sharding por tenant (se necessário)
- [ ] Evolução de padrões

---

## Referências

| # | Referência | URL |
|---|-----------|-----|
| [1] | Multi-Tenancy Architecture | https://en.wikipedia.org/wiki/Multitenancy |
| [2] | LGPD - Lei Geral de Proteção de Dados | https://www.gov.br/cidadania/pt-br/acesso-a-informacao/lgpd |
| [3] | HIPAA - Health Insurance Portability and Accountability Act | https://www.hhs.gov/hipaa/ |
| [4] | Row-Level Security in Databases | https://en.wikipedia.org/wiki/Row-level_security |
| [5] | Database Indexing Best Practices | https://use-the-index-luke.com/ |
| [6] | Tenant Isolation Patterns | https://martinfowler.com/articles/multi-tenant-saas-architecture-guide.html |

---

## 📋 Checklist de Revisão Técnica

- [x] ADR segue o formato padrão
- [x] Problema está claramente definido
- [x] Alternativas foram consideradas
- [x] Decisão está bem justificada
- [x] Consequências estão documentadas
- [x] Arquitetura está clara
- [x] Diagramas estão corretos
- [x] Casos de uso cobrem cenários principais
- [x] Riscos foram identificados
- [x] Próximos passos são claros

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** ✅ Aprovado para Implementação

---

> **Relacionado:** [000_PLATFORM_PRINCIPLES.md](../000_PLATFORM_PRINCIPLES.md) | [ADR-001](./ADR-001-central-orchestration.md) | [ADR-002](./ADR-002-canonical-data-model.md) | [ADR-005](./ADR-005-audit-traceability.md)
