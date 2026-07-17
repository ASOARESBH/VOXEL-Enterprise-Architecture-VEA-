# ADR-001: Arquitetura de Orquestração Centralizada

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** ✅ Aprovado  
**Referência Constitucional:** Princípio #1 - Orquestração Centralizada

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

Definir a arquitetura de orquestração centralizada da plataforma VOXEL HUB, onde VOXEL HUB é o único responsável pela orquestração entre módulos, garantindo consistência, rastreabilidade e observabilidade em todas as operações.

---

## Escopo

Este ADR aplica-se a:

- Arquitetura de comunicação entre módulos
- Design de VOXEL HUB como orquestrador central
- Padrões de integração de novos módulos
- Políticas de roteamento e circuit breaking

Este ADR **não** cobre:

- Implementação específica de módulos
- Detalhes de linguagem de programação
- Configuração de infraestrutura
- Políticas de negócio específicas

---

## Contexto

A plataforma VOXEL HUB é uma solução de orquestração de sistemas de diagnóstico por imagem (PACS/RIS) que integra múltiplos módulos especializados:

- **PACS Module**: Gerenciamento de estudos e imagens
- **Viewer Module**: Visualização de imagens médicas
- **Medicos Module**: Gestão de médicos e credenciais
- **Routing Module**: Roteamento de estudos
- **Reporting Module**: Geração de laudos
- **Import Module**: Importação de dados

Esses módulos precisam se comunicar de forma confiável, auditável e escalável.

### Contexto Histórico

Sistemas anteriores sofreram com:

- **Acoplamento direto**: Módulos chamando uns aos outros causava cascata de falhas
- **Falta de auditoria**: Impossível rastrear quem chamou o quê e quando
- **Falta de observabilidade**: Difícil debugar problemas distribuídos
- **Falta de controle**: Sem ponto central para aplicar políticas
- **Falta de escalabilidade**: Difícil adicionar novos módulos

---

## Problema

Como garantir que múltiplos módulos se comuniquem de forma confiável, auditável, observável e escalável, sem criar acoplamento direto entre eles?

### Requisitos

- **Confiabilidade**: Comunicação deve ser resiliente a falhas
- **Auditoria**: Todas as chamadas devem ser registradas
- **Observabilidade**: Deve ser possível rastrear requisições
- **Escalabilidade**: Deve suportar crescimento horizontal
- **Flexibilidade**: Deve permitir evolução independente de módulos
- **Segurança**: Deve aplicar autenticação e autorização
- **Performance**: Deve ter latência baixa

---

## Alternativas Consideradas

### Alternativa 1: Comunicação Ponto-a-Ponto

Cada módulo conhece e chama diretamente outros módulos.

**Vantagens:**
- Simples de implementar inicialmente
- Latência baixa (sem intermediário)

**Desvantagens:**
- Alto acoplamento
- Difícil de auditar
- Cascata de falhas
- Difícil de escalar
- Sem ponto central de controle
- Impossível aplicar políticas globais

**Recomendação:** ❌ Rejeitada

---

### Alternativa 2: Message Broker Centralizado

Todos os módulos se comunicam através de um message broker (RabbitMQ, Kafka).

**Vantagens:**
- Desacoplamento total
- Fácil de escalar
- Fácil de auditar (todos os eventos passam pelo broker)

**Desvantagens:**
- Latência mais alta (assíncrono)
- Complexidade operacional
- Difícil para operações síncronas
- Requer saga pattern para consistência
- Sem ponto central de controle para síncronas

**Recomendação:** ✅ Parcialmente adotada (para operações assíncronas)

---

### Alternativa 3: API Gateway Centralizado

Um API Gateway centralizado roteia todas as requisições para os módulos apropriados.

**Vantagens:**
- Ponto central de controle
- Fácil de auditar
- Fácil de aplicar políticas (rate limiting, autenticação)
- Fácil de observar
- Suporta operações síncronas e assíncronas

**Desvantagens:**
- Ponto único de falha (mitigável com replicação)
- Latência adicional (mitigável com cache)
- Complexidade de implementação

**Recomendação:** ✅ Adotada (para operações síncronas)

---

### Alternativa 4: Orquestração Centralizada (VOXEL HUB)

Um orquestrador centralizado (VOXEL HUB) que combina API Gateway + Message Broker + Orquestração de Workflows.

**Vantagens:**
- Ponto central de controle
- Suporta operações síncronas e assíncronas
- Fácil de auditar
- Fácil de observar
- Fácil de aplicar políticas
- Permite orquestração de workflows complexos
- Permite roteamento inteligente

**Desvantagens:**
- Maior complexidade
- Requer investimento em desenvolvimento
- Requer expertise em orquestração

**Recomendação:** ✅ Adotada (solução completa)

---

## Decisão Adotada

**VOXEL HUB será o orquestrador centralizado** da plataforma, responsável por:

1. **Roteamento**: Rotear requisições para módulos apropriados
2. **Orquestração**: Orquestrar workflows complexos entre módulos
3. **Auditoria**: Registrar todas as operações
4. **Observabilidade**: Gerar logs, métricas e traces
5. **Segurança**: Aplicar autenticação e autorização
6. **Resiliência**: Implementar circuit breakers e retry policies
7. **Escalabilidade**: Suportar crescimento horizontal

### Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                        Clientes Externos                     │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│                      VOXEL HUB (Orquestrador)               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ API Gateway                                          │   │
│  │ - Roteamento                                         │   │
│  │ - Autenticação/Autorização                          │   │
│  │ - Rate Limiting                                      │   │
│  │ - Validação de Input                                │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Orquestrador de Workflows                           │   │
│  │ - Orquestração de operações complexas               │   │
│  │ - Saga Pattern para transações distribuídas         │   │
│  │ - Compensação de falhas                             │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Service Registry                                     │   │
│  │ - Registro de módulos                               │   │
│  │ - Health checks                                      │   │
│  │ - Descoberta de serviços                            │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Audit & Observability                               │   │
│  │ - Logging centralizado                              │   │
│  │ - Métricas Prometheus                               │   │
│  │ - Traces distribuídos (OpenTelemetry)              │   │
│  │ - Alertas                                           │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────┬────────────────────────────────────────────────┘
             │
   ┌─────────┼─────────┬──────────┬──────────┬──────────┐
   ▼         ▼         ▼          ▼          ▼          ▼
┌──────┐ ┌──────┐ ┌────────┐ ┌────────┐ ┌──────────┐ ┌────────┐
│ PACS │ │Viewer│ │Medicos │ │Routing │ │Reporting │ │ Import │
│Module│ │Module│ │ Module │ │ Module │ │ Module   │ │ Module │
└──────┘ └──────┘ └────────┘ └────────┘ └──────────┘ └────────┘
```

---

## Arquitetura

### Componentes Principais

#### 1. API Gateway

Ponto de entrada único para todas as requisições externas.

**Responsabilidades:**
- Roteamento de requisições
- Autenticação via JWT/OAuth2
- Autorização baseada em roles
- Rate limiting
- Validação de input
- Transformação de requisições/respostas

**Tecnologia:** Kong, AWS API Gateway, ou Nginx

#### 2. Orquestrador de Workflows

Orquestra operações complexas que envolvem múltiplos módulos.

**Responsabilidades:**
- Orquestração de workflows
- Implementação de saga pattern
- Compensação de falhas
- Retry policies
- Timeout handling

**Tecnologia:** Temporal, Cadence, ou custom

#### 3. Service Registry

Mantém registro de todos os módulos disponíveis.

**Responsabilidades:**
- Registro de módulos
- Health checks
- Descoberta de serviços
- Remoção de módulos não saudáveis

**Tecnologia:** Consul, Eureka, ou Kubernetes Service Discovery

#### 4. Audit & Observability

Centraliza auditoria, logging e observabilidade.

**Responsabilidades:**
- Logging centralizado
- Métricas Prometheus
- Traces distribuídos
- Alertas

**Tecnologia:** ELK Stack, Prometheus, Jaeger

### Fluxo de Requisição

```
1. Cliente envia requisição para VOXEL HUB
   GET /api/v1/studies/{id}

2. API Gateway recebe requisição
   - Valida autenticação (JWT)
   - Valida autorização (roles)
   - Valida input
   - Gera trace ID

3. Service Registry consulta módulo apropriado
   - Identifica que PACS Module deve responder
   - Verifica health do PACS Module

4. Requisição é roteada para PACS Module
   - Trace ID é propagado em headers
   - Requisição é registrada em audit log

5. PACS Module processa requisição
   - Executa lógica de negócio
   - Registra operação em seu audit log
   - Retorna resposta

6. VOXEL HUB recebe resposta
   - Registra resposta em audit log
   - Gera métrica de latência
   - Retorna resposta para cliente

7. Cliente recebe resposta
```

---

## Diagramas

### Diagrama de Sequência: Operação Síncrona

```mermaid
sequenceDiagram
    participant Client as Cliente Externo
    participant Gateway as API Gateway
    participant Registry as Service Registry
    participant PACS as PACS Module
    participant Audit as Audit Log

    Client->>Gateway: GET /api/v1/studies/{id}
    Gateway->>Gateway: Validar autenticação
    Gateway->>Gateway: Validar autorização
    Gateway->>Gateway: Gerar trace ID
    Gateway->>Registry: Descobrir PACS Module
    Registry-->>Gateway: URL do PACS Module
    Gateway->>PACS: GET /studies/{id} (com trace ID)
    PACS->>PACS: Processar requisição
    PACS->>Audit: Registrar leitura de estudo
    PACS-->>Gateway: Resposta com dados
    Gateway->>Audit: Registrar requisição bem-sucedida
    Gateway-->>Client: Resposta com dados
```

### Diagrama de Sequência: Operação Assíncrona

```mermaid
sequenceDiagram
    participant Client as Cliente Externo
    participant Gateway as API Gateway
    participant Orchestrator as Orquestrador
    participant Broker as Message Broker
    participant PACS as PACS Module
    participant Routing as Routing Module
    participant Audit as Audit Log

    Client->>Gateway: POST /api/v1/studies (criar estudo)
    Gateway->>Gateway: Validar autenticação
    Gateway->>Gateway: Gerar trace ID
    Gateway->>Orchestrator: Orquestrar criação de estudo
    Orchestrator->>Audit: Registrar início de workflow
    Orchestrator->>PACS: Criar estudo (síncrono)
    PACS-->>Orchestrator: Estudo criado
    Orchestrator->>Broker: Publicar evento StudyCreated
    Orchestrator-->>Gateway: Aceitar requisição (202)
    Gateway-->>Client: Resposta 202 Accepted
    Broker->>Routing: StudyCreated event
    Routing->>Routing: Processar roteamento
    Routing->>Audit: Registrar roteamento
    Broker->>PACS: StudyCreated event
    PACS->>PACS: Atualizar índices
    PACS->>Audit: Registrar atualização
```

### Diagrama de Componentes

```mermaid
graph TB
    subgraph "VOXEL HUB"
        AG["API Gateway<br/>- Roteamento<br/>- Autenticação<br/>- Rate Limiting"]
        OR["Orquestrador<br/>- Workflows<br/>- Sagas<br/>- Compensação"]
        SR["Service Registry<br/>- Descoberta<br/>- Health Checks"]
        AO["Audit & Observability<br/>- Logs<br/>- Métricas<br/>- Traces"]
    end
    
    subgraph "Módulos"
        PACS["PACS Module"]
        VIEWER["Viewer Module"]
        MEDICOS["Medicos Module"]
        ROUTING["Routing Module"]
    end
    
    subgraph "Infraestrutura"
        MB["Message Broker<br/>RabbitMQ/Kafka"]
        DB["Banco de Dados<br/>Centralizado"]
        CACHE["Cache Distribuído<br/>Redis"]
    end
    
    AG -->|Roteia| PACS
    AG -->|Roteia| VIEWER
    AG -->|Roteia| MEDICOS
    AG -->|Roteia| ROUTING
    
    OR -->|Orquestra| PACS
    OR -->|Orquestra| ROUTING
    OR -->|Orquestra| MEDICOS
    
    SR -->|Descobre| PACS
    SR -->|Descobre| VIEWER
    SR -->|Descobre| MEDICOS
    SR -->|Descobre| ROUTING
    
    PACS -->|Publica eventos| MB
    ROUTING -->|Publica eventos| MB
    MB -->|Consome eventos| PACS
    MB -->|Consome eventos| ROUTING
    
    AO -->|Coleta logs| PACS
    AO -->|Coleta logs| VIEWER
    AO -->|Coleta logs| MEDICOS
    AO -->|Coleta logs| ROUTING
    
    PACS -->|Lê/Escreve| DB
    VIEWER -->|Lê| DB
    MEDICOS -->|Lê/Escreve| DB
    ROUTING -->|Lê/Escreve| DB
    
    PACS -->|Cache| CACHE
    VIEWER -->|Cache| CACHE
    MEDICOS -->|Cache| CACHE
```

---

## Casos de Uso

### Caso de Uso 1: Consultar Estudo

**Ator:** Médico  
**Pré-condição:** Médico autenticado, estudo existe  
**Fluxo:**

1. Médico solicita estudo via VOXEL HUB
2. API Gateway autentica médico
3. API Gateway autoriza acesso ao estudo (verifica tenant)
4. Service Registry descobre PACS Module
5. VOXEL HUB roteia para PACS Module
6. PACS Module retorna dados do estudo
7. VOXEL HUB registra auditoria
8. Médico recebe dados

**Pós-condição:** Auditoria registrada, trace completo disponível

---

### Caso de Uso 2: Criar Estudo e Rotear

**Ator:** Sistema externo  
**Pré-condição:** Sistema autenticado, dados válidos  
**Fluxo:**

1. Sistema externo solicita criação de estudo
2. API Gateway autentica sistema
3. Orquestrador inicia workflow
4. Orquestrador chama PACS Module para criar estudo
5. PACS Module cria estudo e retorna ID
6. Orquestrador publica evento StudyCreated
7. Routing Module consome evento e roteia estudo
8. Routing Module publica evento StudyRouted
9. Orquestrador retorna confirmação
10. Auditoria registra todas as operações

**Pós-condição:** Estudo criado, roteado e auditado

---

### Caso de Uso 3: Falha em Módulo

**Ator:** Sistema  
**Pré-condição:** PACS Module indisponível  
**Fluxo:**

1. Cliente solicita operação
2. API Gateway roteia para PACS Module
3. PACS Module não responde (timeout)
4. Circuit breaker detecta falha
5. VOXEL HUB registra falha em auditoria
6. VOXEL HUB retorna erro 503 Service Unavailable
7. Cliente recebe erro com trace ID
8. Alerta é disparado para ops

**Pós-condição:** Falha registrada, alerta disparado, trace disponível

---

## Regras de Negócio

| # | Regra | Descrição |
|---|-------|-----------|
| RN1 | Orquestração Centralizada | Toda comunicação entre módulos passa por VOXEL HUB |
| RN2 | Auditoria Obrigatória | Toda operação é registrada em audit log |
| RN3 | Rastreabilidade | Toda requisição tem trace ID único |
| RN4 | Isolamento de Tenant | Requisições são filtradas por tenant |
| RN5 | Autenticação | Toda requisição requer autenticação |
| RN6 | Autorização | Toda requisição requer autorização |
| RN7 | Rate Limiting | Requisições são limitadas por cliente |
| RN8 | Circuit Breaking | Falhas em módulos são detectadas e isoladas |
| RN9 | Retry Policies | Requisições falhas são retentadas com backoff |
| RN10 | Timeout | Requisições têm timeout máximo de 30 segundos |

---

## Dependências

### Dependências Internas

- **Constituição da Plataforma** (000_PLATFORM_PRINCIPLES.md)
- **ADR-002**: Modelo Canônico de Dados
- **ADR-003**: Comunicação entre Módulos via APIs e Eventos
- **ADR-004**: Multi-Tenancy por Design
- **ADR-005**: Auditoria e Rastreabilidade Obrigatórias

### Dependências Externas

- **Kong** ou **AWS API Gateway**: API Gateway
- **Temporal** ou **Cadence**: Orquestrador de Workflows
- **Consul** ou **Kubernetes**: Service Registry
- **RabbitMQ** ou **Kafka**: Message Broker
- **ELK Stack** ou **Datadog**: Logging e Observabilidade
- **Prometheus**: Métricas
- **Jaeger** ou **Zipkin**: Traces Distribuídos

---

## Riscos e Mitigação

| # | Risco | Probabilidade | Impacto | Mitigação |
|---|-------|---------------|--------|-----------|
| R1 | VOXEL HUB é ponto único de falha | Alta | Crítico | Replicação ativa-ativa, failover automático |
| R2 | Latência adicional de orquestração | Média | Médio | Cache, otimização de roteamento |
| R3 | Complexidade operacional | Média | Médio | Documentação, treinamento, automação |
| R4 | Segurança de API Gateway | Média | Crítico | WAF, rate limiting, validação rigorosa |
| R5 | Consistência de dados | Média | Alto | Saga pattern, compensação, idempotência |
| R6 | Performance de auditoria | Baixa | Médio | Indexação, particionamento, retenção |
| R7 | Escalabilidade de Service Registry | Baixa | Alto | Replicação, sharding, cache |

---

## Consequências

### Positivas

- ✅ **Desacoplamento**: Módulos são independentes
- ✅ **Auditoria**: Todas as operações são rastreáveis
- ✅ **Observabilidade**: Fácil debugar problemas distribuídos
- ✅ **Segurança**: Ponto central para aplicar políticas
- ✅ **Escalabilidade**: Fácil adicionar novos módulos
- ✅ **Resiliência**: Falhas em módulos não afetam outros
- ✅ **Flexibilidade**: Módulos podem evoluir independentemente

### Negativas

- ❌ **Complexidade**: Arquitetura mais complexa
- ❌ **Latência**: Requisições têm latência adicional
- ❌ **Custo**: Requer investimento em desenvolvimento
- ❌ **Operações**: Requer expertise em orquestração
- ❌ **Debugging**: Mais difícil debugar localmente

### Mitigações

- Documentação completa
- Treinamento de equipes
- Ferramentas de debugging
- Simulação de ambiente local
- Investimento em automação

---

## Próximos Passos

### Imediato (Semana 1-2)

- [ ] Implementar API Gateway básico
- [ ] Implementar Service Registry
- [ ] Implementar Audit Log
- [ ] Documentar padrões de integração

### Curto Prazo (Mês 1)

- [ ] Implementar Orquestrador de Workflows
- [ ] Implementar Circuit Breaker
- [ ] Implementar Retry Policies
- [ ] Integrar primeiro módulo (PACS)

### Médio Prazo (Trimestre 1)

- [ ] Integrar todos os módulos
- [ ] Implementar observabilidade completa
- [ ] Testes de carga e performance
- [ ] Testes de failover

### Longo Prazo (Ano 1)

- [ ] Otimizações de performance
- [ ] Expansão de recursos
- [ ] Evolução de padrões
- [ ] Consolidação de lições aprendidas

---

## Referências

| # | Referência | URL |
|---|-----------|-----|
| [1] | API Gateway Pattern | https://microservices.io/patterns/apigateway.html |
| [2] | Service Registry Pattern | https://microservices.io/patterns/service-registry.html |
| [3] | Saga Pattern | https://microservices.io/patterns/data/saga.html |
| [4] | Circuit Breaker Pattern | https://martinfowler.com/bliki/CircuitBreaker.html |
| [5] | Distributed Tracing | https://opentelemetry.io/ |
| [6] | Kong API Gateway | https://konghq.com/ |
| [7] | Temporal Workflows | https://temporal.io/ |
| [8] | Consul Service Registry | https://www.consul.io/ |

---

## 📋 Checklist de Revisão Técnica

- [x] ADR segue o formato padrão
- [x] Problema está claramente definido
- [x] Alternativas foram consideradas
- [x] Decisão está bem justificada
- [x] Consequências estão documentadas
- [x] Arquitetura está clara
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

> **Relacionado:** [000_PLATFORM_PRINCIPLES.md](../000_PLATFORM_PRINCIPLES.md) | [ADR-002](./ADR-002-canonical-data-model.md) | [ADR-003](./ADR-003-module-communication.md)
