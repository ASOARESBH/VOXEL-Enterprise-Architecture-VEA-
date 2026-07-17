# ADR-005: Auditoria e Rastreabilidade Obrigatórias

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** ✅ Aprovado  
**Referência Constitucional:** Princípios #4 e #10 - Auditoria e Rastreabilidade Obrigatórias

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

Definir que **todo evento de negócio deve ser auditável e rastreável**, garantindo conformidade regulatória, investigabilidade de incidentes e rastreabilidade completa de operações.

---

## Escopo

Este ADR aplica-se a:

- Auditoria de operações
- Rastreabilidade de requisições
- Logging centralizado
- Retenção de dados de auditoria
- Investigação de incidentes

Este ADR **não** cobre:

- Políticas de retenção específicas por cliente
- Análise de logs
- Alertas baseados em logs
- Relatórios de auditoria

---

## Contexto

A plataforma VOXEL HUB opera em ambiente altamente regulado:

- **LGPD** (Lei Geral de Proteção de Dados): Exige rastreabilidade de acesso a dados pessoais
- **HIPAA** (Health Insurance Portability and Accountability Act): Exige auditoria de acesso a dados de saúde
- **Conformidade Hospitalar**: Exige rastreabilidade de operações médicas

Requisitos de auditoria incluem:

- **Quem**: Qual usuário executou a operação
- **O Quê**: Qual operação foi executada
- **Quando**: Data e hora da operação
- **Onde**: Em qual sistema/módulo
- **Por Quê**: Contexto da operação
- **Como**: Detalhes técnicos da operação
- **Resultado**: Sucesso ou falha

---

## Problema

Como garantir que todas as operações sejam auditáveis, rastreáveis e conformes com regulamentações, sem criar overhead excessivo?

### Requisitos

- **Auditoria Completa**: Todas as operações são registradas
- **Rastreabilidade**: Requisições podem ser rastreadas de ponta a ponta
- **Conformidade**: Atende LGPD, HIPAA e outras regulamentações
- **Performance**: Sem degradação significativa de performance
- **Retenção**: Dados de auditoria são retidos conforme regulamentações
- **Integridade**: Dados de auditoria não podem ser alterados
- **Investigabilidade**: Fácil investigar incidentes

---

## Alternativas Consideradas

### Alternativa 1: Sem Auditoria

Sem auditoria centralizada, cada módulo faz seu próprio logging.

**Vantagens:**
- Simples de implementar
- Sem overhead centralizado

**Desvantagens:**
- Inconsistência entre módulos
- Difícil rastrear requisições
- Não atende conformidade
- Difícil investigar incidentes
- Sem ponto central de controle

**Recomendação:** ❌ Rejeitada (não atende conformidade)

---

### Alternativa 2: Auditoria Centralizada Síncrona

Todas as operações registram em audit log centralizado de forma síncrona.

**Vantagens:**
- Garantia de registro
- Simples de implementar
- Conformidade atendida

**Desvantagens:**
- Latência adicional
- Risco de degradação de performance
- Ponto único de falha

**Recomendação:** 🟡 Parcialmente adotada (para operações críticas)

---

### Alternativa 3: Auditoria Centralizada Assíncrona

Todas as operações registram em audit log centralizado de forma assíncrona.

**Vantagens:**
- Sem latência adicional
- Escalável
- Desacoplado

**Desvantagens:**
- Garantia eventual de registro
- Mais complexo de implementar
- Risco de perda de eventos

**Recomendação:** ✅ Adotada (com garantias de entrega)

---

### Alternativa 4: Auditoria Híbrida

Operações críticas registram de forma síncrona, outras de forma assíncrona.

**Vantagens:**
- Melhor dos dois mundos
- Conformidade atendida
- Performance otimizada

**Desvantagens:**
- Complexidade aumentada
- Requer categorização de operações

**Recomendação:** ✅ Adotada (solução completa)

---

## Decisão Adotada

**Auditoria híbrida será implementada:**

1. **Operações críticas** (mudanças de estado): Auditoria síncrona
2. **Operações não-críticas** (leituras): Auditoria assíncrona
3. **Trace ID único**: Todas as requisições têm trace ID
4. **Logging estruturado**: Logs em formato JSON
5. **Retenção de 7 anos**: Dados de auditoria retidos conforme regulamentações
6. **Imutabilidade**: Dados de auditoria não podem ser alterados

### Eventos Auditáveis

| Categoria | Exemplos | Tipo |
|-----------|----------|------|
| Acesso | Login, Logout, Impersonação | Crítico |
| Criação | Criar estudo, Criar laudo | Crítico |
| Modificação | Atualizar estudo, Atualizar laudo | Crítico |
| Exclusão | Deletar estudo, Deletar laudo | Crítico |
| Leitura | Consultar estudo, Consultar laudo | Não-crítico |
| Exportação | Exportar dados, Gerar relatório | Crítico |
| Configuração | Alterar configuração, Alterar permissão | Crítico |

---

## Arquitetura

### Estrutura de Auditoria

```
┌─────────────────────────────────────────────────────┐
│            VOXEL HUB (Orquestrador)                 │
│  ┌───────────────────────────────────────────────┐  │
│  │ Audit Interceptor                             │  │
│  │ - Intercepta todas as requisições              │  │
│  │ - Extrai informações de auditoria             │  │
│  │ - Gera trace ID                               │  │
│  │ - Determina tipo de auditoria (crítico/não)   │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
         │
    ┌────┴────────────────────┐
    │                         │
    ▼                         ▼
┌──────────────────┐    ┌──────────────────┐
│ Auditoria Síncrona│    │ Auditoria Assíncrona
│ (Crítica)        │    │ (Não-crítica)
│ - Bloqueante     │    │ - Não-bloqueante
│ - Garantida      │    │ - Eventual
└────────┬─────────┘    └────────┬─────────┘
         │                      │
         ▼                      ▼
    ┌─────────────────────────────────┐
    │   Audit Log Centralizado        │
    │   - Imutável                    │
    │   - Retenção de 7 anos          │
    │   - Indexado por tenant         │
    │   - Criptografado               │
    └─────────────────────────────────┘
```

### Estrutura de Trace ID

```
┌─────────────────────────────────────────────────────┐
│            Requisição com Trace ID                  │
│                                                     │
│  GET /api/v1/studies/123                           │
│  Headers:                                           │
│    X-Trace-ID: 550e8400-e29b-41d4-a716-446655440000│
│    X-Tenant-ID: 1                                   │
│    Authorization: Bearer {token}                    │
└─────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│         VOXEL HUB                                   │
│  - Registra trace ID em audit log                   │
│  - Propaga trace ID para módulos                    │
│  - Propaga trace ID para message broker             │
└─────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│         Módulo (ex: PACS)                           │
│  - Recebe trace ID em headers                       │
│  - Registra trace ID em logs                        │
│  - Propaga trace ID para banco de dados             │
└─────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│         Banco de Dados                              │
│  - Registra trace ID em audit log                   │
│  - Correlaciona operações por trace ID              │
└─────────────────────────────────────────────────────┘
```

### Estrutura de Registro de Auditoria

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "traceId": "550e8400-e29b-41d4-a716-446655440000",
  "tenantId": 1,
  "userId": 123,
  "userName": "dr.silva@clinica.com",
  "action": "CREATE_STUDY",
  "entity": "Study",
  "entityId": "study-456",
  "status": "SUCCESS",
  "statusCode": 201,
  "method": "POST",
  "path": "/api/v1/studies",
  "sourceIp": "192.168.1.100",
  "userAgent": "Mozilla/5.0...",
  "timestamp": "2026-07-17T22:39:00Z",
  "duration": 125,
  "details": {
    "patientId": "patient-789",
    "patientName": "João Silva",
    "modality": "CT",
    "description": "Tomografia de Tórax"
  },
  "changes": {
    "before": null,
    "after": {
      "id": "study-456",
      "status": "PENDING",
      "createdAt": "2026-07-17T22:39:00Z"
    }
  },
  "error": null,
  "metadata": {
    "module": "pacs",
    "version": "1.0.0",
    "environment": "production"
  }
}
```

---

## Diagramas

### Diagrama de Fluxo de Auditoria

```mermaid
sequenceDiagram
    participant Client as Cliente
    participant VH as VOXEL HUB
    participant Module as Módulo
    participant AuditSync as Audit Síncrono
    participant AuditAsync as Audit Assíncrono
    participant AuditLog as Audit Log

    Client->>VH: POST /studies (criar estudo)
    VH->>VH: Gerar trace ID
    VH->>VH: Determinar tipo (crítico)
    VH->>Module: POST /studies (com trace ID)
    Module->>Module: Processar requisição
    Module->>AuditSync: Registrar auditoria
    AuditSync->>AuditLog: Salvar registro
    AuditLog-->>AuditSync: ✓ Confirmado
    AuditSync-->>Module: ✓ Auditado
    Module-->>VH: HTTP 201
    VH->>AuditAsync: Registrar auditoria
    AuditAsync->>AuditLog: Salvar registro (assíncrono)
    VH-->>Client: HTTP 201
```

### Diagrama de Rastreamento de Requisição

```mermaid
graph LR
    A["Cliente<br/>Trace ID: 550e8400"] --> B["VOXEL HUB<br/>Registra trace"]
    B --> C["PACS Module<br/>Recebe trace"]
    C --> D["Banco de Dados<br/>Registra trace"]
    D --> E["Audit Log<br/>Correlaciona por trace"]
    
    style A fill:#90EE90
    style B fill:#FFD700
    style C fill:#87CEEB
    style D fill:#DDA0DD
    style E fill:#F08080
```

### Diagrama de Retenção de Dados

```mermaid
graph TB
    A["Evento Auditado<br/>Dia 0"] --> B["Retenção Ativa<br/>7 anos"]
    B --> C["Arquivo<br/>Ano 7"]
    C --> D["Exclusão<br/>Ano 8"]
    
    style A fill:#90EE90
    style B fill:#FFD700
    style C fill:#87CEEB
    style D fill:#F08080
```

---

## Casos de Uso

### Caso de Uso 1: Criar Estudo (Operação Crítica)

**Ator:** Técnico de Radiologia  
**Fluxo:**

1. Técnico cria novo estudo
2. VOXEL HUB gera trace ID
3. VOXEL HUB determina operação como crítica
4. VOXEL HUB roteia para PACS Module
5. PACS Module cria estudo
6. PACS Module registra auditoria de forma síncrona
7. Auditoria é salva em Audit Log
8. PACS Module retorna confirmação
9. VOXEL HUB registra auditoria de forma assíncrona
10. Técnico recebe confirmação

**Pós-condição:** Operação auditada e rastreável

---

### Caso de Uso 2: Consultar Estudo (Operação Não-crítica)

**Ator:** Médico  
**Fluxo:**

1. Médico consulta estudo
2. VOXEL HUB gera trace ID
3. VOXEL HUB determina operação como não-crítica
4. VOXEL HUB roteia para PACS Module
5. PACS Module retorna dados
6. VOXEL HUB registra auditoria de forma assíncrona
7. Médico recebe dados
8. Auditoria é salva em background

**Pós-condição:** Operação auditada sem latência adicional

---

### Caso de Uso 3: Investigar Incidente

**Ator:** Investigador de Segurança  
**Fluxo:**

1. Investigador detecta possível violação de segurança
2. Investigador consulta Audit Log com trace ID
3. Audit Log retorna todas as operações correlacionadas
4. Investigador analisa sequência de eventos
5. Investigador identifica causa raiz
6. Investigador gera relatório

**Pós-condição:** Incidente investigado, causa raiz identificada

---

## Regras de Negócio

| # | Regra | Descrição |
|---|-------|-----------|
| RN1 | Auditoria Obrigatória | Toda operação é auditada |
| RN2 | Trace ID Único | Toda requisição tem trace ID único |
| RN3 | Operações Críticas | Auditoria síncrona para mudanças de estado |
| RN4 | Operações Não-críticas | Auditoria assíncrona para leituras |
| RN5 | Retenção de 7 Anos | Dados de auditoria retidos conforme LGPD |
| RN6 | Imutabilidade | Dados de auditoria não podem ser alterados |
| RN7 | Isolamento por Tenant | Auditoria isolada por tenant |
| RN8 | Criptografia | Dados sensíveis criptografados |
| RN9 | Integridade | Hash para verificar integridade |
| RN10 | Investigabilidade | Fácil rastrear requisições por trace ID |

---

## Dependências

### Dependências Internas

- **Constituição da Plataforma** (000_PLATFORM_PRINCIPLES.md)
- **ADR-001**: Arquitetura de Orquestração Centralizada
- **ADR-003**: Comunicação entre Módulos via APIs e Eventos
- **ADR-004**: Multi-Tenancy por Design

### Dependências Externas

- **Banco de Dados**: Suporte a armazenamento de audit logs
- **Message Broker**: Para auditoria assíncrona
- **Logging**: ELK Stack, Datadog ou similar
- **Criptografia**: Suporte a criptografia de dados sensíveis

---

## Riscos e Mitigação

| # | Risco | Probabilidade | Impacto | Mitigação |
|---|-------|---------------|--------|-----------|
| R1 | Perda de registros de auditoria | Baixa | Crítico | Replicação, backup, redundância |
| R2 | Degradação de performance | Média | Médio | Auditoria assíncrona, indexação |
| R3 | Armazenamento excessivo | Média | Médio | Retenção, arquivamento, compressão |
| R4 | Acesso não autorizado a audit log | Baixa | Crítico | Criptografia, RBAC, auditoria de auditoria |
| R5 | Corrupção de dados de auditoria | Baixa | Crítico | Hash, checksums, replicação |
| R6 | Conformidade não atendida | Baixa | Crítico | Auditoria regular, testes de conformidade |

---

## Consequências

### Positivas

- ✅ **Conformidade**: Atende LGPD, HIPAA e outras regulamentações
- ✅ **Investigabilidade**: Fácil investigar incidentes
- ✅ **Rastreabilidade**: Requisições rastreáveis de ponta a ponta
- ✅ **Segurança**: Detecção de anomalias
- ✅ **Responsabilidade**: Usuários são responsáveis por suas ações
- ✅ **Integridade**: Dados de auditoria íntegros

### Negativas

- ❌ **Armazenamento**: Requer armazenamento significativo
- ❌ **Complexidade**: Aumenta complexidade da arquitetura
- ❌ **Performance**: Pode impactar performance se não otimizado
- ❌ **Custo**: Custo de armazenamento e processamento

### Mitigações

- Auditoria assíncrona para operações não-críticas
- Indexação e particionamento de dados
- Compressão e arquivamento
- Otimização de queries

---

## Próximos Passos

### Imediato (Semana 1-2)

- [ ] Implementar Audit Log centralizado
- [ ] Implementar geração de Trace ID
- [ ] Implementar auditoria síncrona para operações críticas
- [ ] Definir eventos auditáveis

### Curto Prazo (Mês 1)

- [ ] Implementar auditoria assíncrona
- [ ] Implementar propagação de Trace ID
- [ ] Implementar isolamento por tenant
- [ ] Testes de auditoria

### Médio Prazo (Trimestre 1)

- [ ] Implementar criptografia de dados sensíveis
- [ ] Implementar retenção de dados
- [ ] Testes de conformidade
- [ ] Documentação completa

### Longo Prazo (Ano 1)

- [ ] Otimizações de performance
- [ ] Ferramentas de investigação
- [ ] Análise de padrões
- [ ] Consolidação de lições aprendidas

---

## Referências

| # | Referência | URL |
|---|-----------|-----|
| [1] | LGPD - Lei Geral de Proteção de Dados | https://www.gov.br/cidadania/pt-br/acesso-a-informacao/lgpd |
| [2] | HIPAA - Health Insurance Portability and Accountability Act | https://www.hhs.gov/hipaa/ |
| [3] | Audit Logging Best Practices | https://owasp.org/www-community/attacks/Audit_Log_Injection |
| [4] | Distributed Tracing | https://opentelemetry.io/ |
| [5] | ELK Stack | https://www.elastic.co/what-is/elk-stack |
| [6] | Data Retention Policies | https://en.wikipedia.org/wiki/Data_retention |
| [7] | Immutable Audit Logs | https://aws.amazon.com/blogs/database/build-immutable-audit-logs/ |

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

> **Relacionado:** [000_PLATFORM_PRINCIPLES.md](../000_PLATFORM_PRINCIPLES.md) | [ADR-001](./ADR-001-central-orchestration.md) | [ADR-003](./ADR-003-module-communication.md) | [ADR-004](./ADR-004-multitenancy-by-design.md)
