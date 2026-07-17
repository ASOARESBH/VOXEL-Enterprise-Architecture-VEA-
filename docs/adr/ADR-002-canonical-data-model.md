# ADR-002: Modelo Canônico de Dados

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** ✅ Aprovado  
**Referência Constitucional:** Princípio #6 - Modelo Canônico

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

Definir um modelo canônico de dados único que serve como contrato entre módulos, garantindo consistência, validação centralizada e facilidade de integração.

---

## Escopo

Este ADR aplica-se a:

- Definição de entidades canônicas
- Validação de dados em VOXEL HUB
- Mapeamento entre modelos internos de módulos
- Versionamento de modelo canônico

Este ADR **não** cobre:

- Implementação específica de módulos
- Esquema de banco de dados de módulos
- Transformações de dados específicas
- Políticas de retenção de dados

---

## Contexto

A plataforma VOXEL HUB integra múltiplos módulos que precisam compartilhar dados sobre:

- **Estudos** (exames de imagem)
- **Imagens** (arquivos DICOM)
- **Laudos** (interpretações médicas)
- **Médicos** (profissionais de saúde)
- **Tenants** (clientes/organizações)
- **Usuários** (contas de acesso)

Cada módulo pode ter sua própria representação interna desses dados, mas a comunicação entre módulos deve usar um modelo único e bem definido.

### Contexto Histórico

Sistemas anteriores sofreram com:

- **Ambiguidade**: Diferentes módulos interpretavam dados de forma diferente
- **Validação inconsistente**: Cada módulo validava dados de forma diferente
- **Integração difícil**: Novos módulos precisavam conhecer todos os outros
- **Evolução bloqueada**: Mudanças em um módulo quebrava integração com outros
- **Qualidade de dados**: Dados inconsistentes entre módulos

---

## Problema

Como garantir que múltiplos módulos compartilhem dados de forma consistente, sem criar acoplamento direto entre eles?

### Requisitos

- **Consistência**: Mesma entidade tem mesma representação
- **Validação**: Validação centralizada e consistente
- **Flexibilidade**: Permite evolução de módulos
- **Compatibilidade**: Suporta múltiplas versões
- **Clareza**: Modelo é claro e bem documentado
- **Extensibilidade**: Permite adicionar novos campos

---

## Alternativas Consideradas

### Alternativa 1: Sem Modelo Canônico

Cada módulo define seu próprio modelo e outros módulos precisam conhecer todos.

**Vantagens:**
- Flexibilidade máxima
- Sem overhead de mapeamento

**Desvantagens:**
- Alto acoplamento
- Validação inconsistente
- Integração difícil
- Qualidade de dados ruim
- Escalabilidade ruim

**Recomendação:** ❌ Rejeitada

---

### Alternativa 2: Modelo Canônico Rígido

Um modelo canônico fixo que não pode mudar.

**Vantagens:**
- Simplicidade
- Validação consistente
- Integração fácil

**Desvantagens:**
- Não permite evolução
- Módulos precisam se adaptar
- Pode não atender todos os casos

**Recomendação:** ❌ Rejeitada

---

### Alternativa 3: Modelo Canônico Versionado

Um modelo canônico que evolui através de versionamento semântico.

**Vantagens:**
- Validação consistente
- Integração fácil
- Permite evolução
- Compatibilidade com versões anteriores
- Suporta múltiplas versões simultaneamente

**Desvantagens:**
- Complexidade de versionamento
- Requer gerenciamento de versões

**Recomendação:** ✅ Adotada

---

## Decisão Adotada

**Um modelo canônico versionado será definido** em JSON Schema, que:

1. Define todas as entidades principais
2. É validado em VOXEL HUB
3. Evolui através de versionamento semântico
4. Suporta múltiplas versões simultaneamente
5. É mapeado para modelos internos de módulos

### Entidades Canônicas

As seguintes entidades são definidas no modelo canônico:

| Entidade | Descrição | Versão |
|----------|-----------|--------|
| Study | Estudo/Exame de imagem | 1.0.0 |
| Image | Arquivo DICOM | 1.0.0 |
| Report | Laudo/Interpretação | 1.0.0 |
| Physician | Médico/Profissional | 1.0.0 |
| Tenant | Cliente/Organização | 1.0.0 |
| User | Usuário/Conta | 1.0.0 |
| Event | Evento de negócio | 1.0.0 |

---

## Arquitetura

### Estrutura do Modelo Canônico

```
canonical-model/
├── v1/
│   ├── study.json
│   ├── image.json
│   ├── report.json
│   ├── physician.json
│   ├── tenant.json
│   ├── user.json
│   └── event.json
├── v2/ (futuro)
│   └── ...
└── README.md
```

### Exemplo: Study (Estudo)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "title": "Study",
  "description": "Estudo de imagem médica",
  "properties": {
    "id": {
      "type": "string",
      "description": "Identificador único do estudo",
      "pattern": "^[a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12}$"
    },
    "tenantId": {
      "type": "string",
      "description": "Identificador do tenant"
    },
    "patientId": {
      "type": "string",
      "description": "Identificador do paciente"
    },
    "patientName": {
      "type": "string",
      "description": "Nome do paciente"
    },
    "patientDOB": {
      "type": "string",
      "format": "date",
      "description": "Data de nascimento do paciente"
    },
    "studyDate": {
      "type": "string",
      "format": "date-time",
      "description": "Data e hora do estudo"
    },
    "modality": {
      "type": "string",
      "enum": ["CR", "CT", "MR", "US", "XA", "RF", "DG", "OT"],
      "description": "Modalidade de imagem (DICOM code)"
    },
    "description": {
      "type": "string",
      "description": "Descrição do estudo"
    },
    "status": {
      "type": "string",
      "enum": ["PENDING", "IN_PROGRESS", "COMPLETED", "ARCHIVED"],
      "description": "Status do estudo"
    },
    "images": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/Image"
      },
      "description": "Imagens do estudo"
    },
    "createdAt": {
      "type": "string",
      "format": "date-time",
      "description": "Data de criação"
    },
    "updatedAt": {
      "type": "string",
      "format": "date-time",
      "description": "Data de atualização"
    }
  },
  "required": [
    "id",
    "tenantId",
    "patientId",
    "patientName",
    "studyDate",
    "modality",
    "status",
    "createdAt"
  ],
  "additionalProperties": false,
  "definitions": {
    "Image": {
      "type": "object",
      "properties": {
        "id": {
          "type": "string",
          "description": "Identificador único da imagem"
        },
        "sopInstanceUid": {
          "type": "string",
          "description": "DICOM SOP Instance UID"
        },
        "instanceNumber": {
          "type": "integer",
          "description": "Número da instância"
        },
        "url": {
          "type": "string",
          "format": "uri",
          "description": "URL para acessar a imagem"
        }
      },
      "required": ["id", "sopInstanceUid", "instanceNumber"]
    }
  }
}
```

---

## Diagramas

### Diagrama de Mapeamento

```mermaid
graph LR
    subgraph "Módulo PACS"
        PACS_Study["Study<br/>(modelo interno)"]
    end
    
    subgraph "Modelo Canônico"
        Canon_Study["Study<br/>(canonical)"]
    end
    
    subgraph "Módulo Viewer"
        Viewer_Study["Study<br/>(modelo interno)"]
    end
    
    subgraph "Módulo Routing"
        Routing_Study["Study<br/>(modelo interno)"]
    end
    
    PACS_Study -->|Mapper| Canon_Study
    Canon_Study -->|Mapper| Viewer_Study
    Canon_Study -->|Mapper| Routing_Study
    
    Canon_Study -->|Validação| Validator["JSON Schema<br/>Validator"]
```

### Diagrama de Fluxo de Validação

```mermaid
sequenceDiagram
    participant Module as Módulo
    participant VOXEL as VOXEL HUB
    participant Validator as Validator
    participant Schema as Schema Registry

    Module->>VOXEL: POST /api/v1/studies (com dados)
    VOXEL->>Schema: Obter schema da versão
    Schema-->>VOXEL: Schema JSON
    VOXEL->>Validator: Validar dados contra schema
    alt Válido
        Validator-->>VOXEL: ✓ Válido
        VOXEL->>Module: Aceitar dados
    else Inválido
        Validator-->>VOXEL: ✗ Erros de validação
        VOXEL-->>Module: Rejeitar com erros
    end
```

### Diagrama de Versionamento

```mermaid
graph TB
    subgraph "v1.0.0"
        V1["Study<br/>- id<br/>- tenantId<br/>- patientId<br/>- studyDate<br/>- modality"]
    end
    
    subgraph "v1.1.0"
        V1_1["Study<br/>- id<br/>- tenantId<br/>- patientId<br/>- studyDate<br/>- modality<br/>- description (novo)"]
    end
    
    subgraph "v2.0.0"
        V2["Study<br/>- id<br/>- tenantId<br/>- patientId<br/>- studyDate<br/>- modality<br/>- description<br/>- priority (novo)<br/>- tags (novo)"]
    end
    
    V1 -->|MINOR| V1_1
    V1_1 -->|MAJOR| V2
    
    style V1 fill:#90EE90
    style V1_1 fill:#FFD700
    style V2 fill:#FF6B6B
```

---

## Casos de Uso

### Caso de Uso 1: Criar Estudo

**Ator:** PACS Module  
**Pré-condição:** Dados válidos  
**Fluxo:**

1. PACS Module prepara dados do estudo
2. PACS Module mapeia para modelo canônico
3. PACS Module envia para VOXEL HUB
4. VOXEL HUB valida contra schema v1.0.0
5. Se válido, VOXEL HUB aceita
6. Se inválido, VOXEL HUB retorna erros

**Pós-condição:** Estudo criado ou erro retornado

---

### Caso de Uso 2: Evoluir Modelo

**Ator:** Arquiteto  
**Pré-condição:** Necessidade de novo campo  
**Fluxo:**

1. Arquiteto propõe novo campo
2. Comitê aprova mudança
3. Novo schema é criado (v1.1.0)
4. Campo é adicionado como opcional
5. Módulos são atualizados gradualmente
6. Após período de transição, campo se torna obrigatório (v2.0.0)

**Pós-condição:** Modelo evoluído, compatibilidade mantida

---

### Caso de Uso 3: Integrar Novo Módulo

**Ator:** Novo Módulo  
**Pré-condição:** Módulo implementado  
**Fluxo:**

1. Novo módulo estuda modelo canônico
2. Novo módulo implementa mapper
3. Novo módulo testa contra schema
4. Novo módulo integra com VOXEL HUB
5. VOXEL HUB valida dados do novo módulo

**Pós-condição:** Novo módulo integrado

---

## Regras de Negócio

| # | Regra | Descrição |
|---|-------|-----------|
| RN1 | Modelo Único | Existe apenas um modelo canônico por entidade |
| RN2 | Validação Centralizada | Validação ocorre em VOXEL HUB |
| RN3 | Versionamento Semântico | Modelo segue versionamento semântico |
| RN4 | Compatibilidade | Versões antigas são suportadas por período mínimo de 6 meses |
| RN5 | Mapeamento Explícito | Cada módulo mapeia explicitamente seu modelo |
| RN6 | Imutabilidade | Campos obrigatórios não podem ser removidos |
| RN7 | Extensibilidade | Novos campos podem ser adicionados como opcionais |
| RN8 | Documentação | Cada campo é documentado com descrição e tipo |
| RN9 | Validação Rigorosa | Validação rejeita dados inválidos |
| RN10 | Auditoria | Mudanças no modelo são auditadas |

---

## Dependências

### Dependências Internas

- **Constituição da Plataforma** (000_PLATFORM_PRINCIPLES.md)
- **ADR-001**: Arquitetura de Orquestração Centralizada
- **ADR-003**: Comunicação entre Módulos via APIs e Eventos

### Dependências Externas

- **JSON Schema**: Definição de modelo
- **Ajv**: Validação de JSON Schema (JavaScript)
- **jsonschema**: Validação de JSON Schema (Python)
- **Schema Registry**: Armazenamento de schemas

---

## Riscos e Mitigação

| # | Risco | Probabilidade | Impacto | Mitigação |
|---|-------|---------------|--------|-----------|
| R1 | Modelo muito rígido | Média | Alto | Revisão periódica, feedback de módulos |
| R2 | Modelo muito flexível | Média | Alto | Validação rigorosa, testes |
| R3 | Evolução lenta | Baixa | Médio | Processo ágil de aprovação |
| R4 | Compatibilidade quebrada | Baixa | Crítico | Versionamento semântico, testes |
| R5 | Validação lenta | Baixa | Médio | Otimização de validador |
| R6 | Documentação desatualizada | Média | Médio | Documentação gerada automaticamente |

---

## Consequências

### Positivas

- ✅ **Consistência**: Dados consistentes entre módulos
- ✅ **Validação**: Validação centralizada e consistente
- ✅ **Integração**: Fácil integrar novos módulos
- ✅ **Qualidade**: Qualidade de dados melhorada
- ✅ **Flexibilidade**: Permite evolução de módulos
- ✅ **Clareza**: Contrato claro entre módulos

### Negativas

- ❌ **Complexidade**: Requer mapeamento entre modelos
- ❌ **Overhead**: Overhead de validação
- ❌ **Rigidez**: Pode ser muito rígido inicialmente
- ❌ **Evolução**: Evolução requer coordenação

### Mitigações

- Documentação clara
- Ferramentas de mapeamento
- Validação otimizada
- Processo ágil de evolução

---

## Próximos Passos

### Imediato (Semana 1-2)

- [ ] Definir schema JSON para Study
- [ ] Definir schema JSON para Image
- [ ] Definir schema JSON para Report
- [ ] Implementar validador

### Curto Prazo (Mês 1)

- [ ] Definir schema para todas as entidades
- [ ] Implementar Schema Registry
- [ ] Integrar validação em VOXEL HUB
- [ ] Documentar modelo canônico

### Médio Prazo (Trimestre 1)

- [ ] Implementar mappers em todos os módulos
- [ ] Testes de validação
- [ ] Testes de compatibilidade
- [ ] Testes de performance

### Longo Prazo (Ano 1)

- [ ] Evolução de modelo
- [ ] Otimizações de performance
- [ ] Ferramentas de geração de código
- [ ] Consolidação de lições aprendidas

---

## Referências

| # | Referência | URL |
|---|-----------|-----|
| [1] | JSON Schema | https://json-schema.org/ |
| [2] | Semantic Versioning | https://semver.org/ |
| [3] | DICOM Standard | https://www.dicomstandard.org/ |
| [4] | Schema Registry | https://docs.confluent.io/platform/current/schema-registry/index.html |
| [5] | Canonical Data Model | https://www.enterpriseintegrationpatterns.com/CanonicalDataModel.html |
| [6] | Ajv JSON Schema Validator | https://ajv.js.org/ |

---

## 📋 Checklist de Revisão Técnica

- [x] ADR segue o formato padrão
- [x] Problema está claramente definido
- [x] Alternativas foram consideradas
- [x] Decisão está bem justificada
- [x] Consequências estão documentadas
- [x] Modelo canônico está definido
- [x] Diagramas estão corretos
- [x] Riscos foram identificados
- [x] Mitigações estão definidas
- [x] Próximos passos são claros

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** ✅ Aprovado para Implementação

---

> **Relacionado:** [000_PLATFORM_PRINCIPLES.md](../000_PLATFORM_PRINCIPLES.md) | [ADR-001](./ADR-001-central-orchestration.md) | [ADR-003](./ADR-003-module-communication.md)
