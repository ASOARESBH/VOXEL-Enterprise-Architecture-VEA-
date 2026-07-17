# ADR-003: Comunicação entre Módulos via APIs e Eventos

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** ✅ Aprovado  
**Referência Constitucional:** Princípio #3 - Comunicação Assíncrona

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

Definir os padrões de comunicação entre módulos através de APIs síncronas (para consultas) e eventos assíncronos (para mudanças de estado), garantindo desacoplamento, resiliência e rastreabilidade.

---

## Escopo

Este ADR aplica-se a:

- Comunicação entre módulos
- Design de APIs REST/gRPC
- Design de eventos de negócio
- Padrões de retry e circuit breaking
- Idempotência e consistência

Este ADR **não** cobre:

- Comunicação com sistemas externos
- Implementação específica de módulos
- Detalhes de infraestrutura
- Políticas de negócio específicas

---

## Contexto

A plataforma VOXEL HUB integra múltiplos módulos que precisam se comunicar de forma confiável:

- **PACS Module**: Gerenciamento de estudos
- **Viewer Module**: Visualização de imagens
- **Medicos Module**: Gestão de médicos
- **Routing Module**: Roteamento de estudos
- **Reporting Module**: Geração de laudos
- **Import Module**: Importação de dados

Existem dois tipos de comunicação:

1. **Síncrona**: Consultas que precisam de resposta imediata
2. **Assíncrona**: Notificações de mudanças de estado

---

## Problema

Como garantir que módulos se comuniquem de forma confiável, sem criar acoplamento direto, mantendo consistência de dados e permitindo evolução independente?

### Requisitos

- **Desacoplamento**: Módulos não conhecem uns aos outros
- **Confiabilidade**: Mensagens não são perdidas
- **Resiliência**: Falhas em um módulo não afetam outros
- **Consistência**: Dados permanecem consistentes
- **Rastreabilidade**: Todas as comunicações são rastreáveis
- **Performance**: Latência aceitável
- **Escalabilidade**: Suporta crescimento

---

## Alternativas Consideradas

### Alternativa 1: Chamadas Síncronas Diretas

Módulos chamam uns aos outros diretamente via HTTP/gRPC.

**Vantagens:**
- Simples de implementar
- Latência baixa
- Fácil de debugar

**Desvantagens:**
- Alto acoplamento
- Cascata de falhas
- Sem ponto central de controle
- Difícil de escalar
- Sem rastreabilidade centralizada

**Recomendação:** ❌ Rejeitada (exceto para consultas via VOXEL HUB)

---

### Alternativa 2: Message Broker Centralizado

Todos os módulos se comunicam através de um message broker.

**Vantagens:**
- Desacoplamento total
- Fácil de escalar
- Fácil de auditar
- Suporta múltiplos consumidores

**Desvantagens:**
- Latência mais alta
- Complexidade operacional
- Difícil para operações síncronas
- Requer saga pattern para consistência

**Recomendação:** ✅ Adotada (para operações assíncronas)

---

### Alternativa 3: Híbrida (APIs + Message Broker)

Usar APIs para consultas síncronas e message broker para eventos assíncronos.

**Vantagens:**
- Melhor dos dois mundos
- APIs para consultas (latência baixa)
- Message broker para eventos (desacoplamento)
- Fácil de escalar
- Fácil de auditar

**Desvantagens:**
- Complexidade aumentada
- Requer expertise em ambos os padrões

**Recomendação:** ✅ Adotada (solução completa)

---

## Decisão Adotada

**Comunicação híbrida será implementada:**

1. **APIs REST/gRPC** para operações síncronas (consultas)
2. **Message Broker** (RabbitMQ/Kafka) para eventos assíncronos
3. **VOXEL HUB** como orquestrador central
4. **Modelo Canônico** para dados compartilhados
5. **Idempotência** garantida em todas as operações

### Tipos de Comunicação

#### 1. Consultas Síncronas (APIs)

Usadas para operações de leitura que precisam de resposta imediata.

**Padrão:**
```
Cliente → VOXEL HUB → Módulo A → Resposta
```

**Exemplos:**
- GET /api/v1/studies/{id}
- GET /api/v1/physicians/{id}
- GET /api/v1/reports/{id}

**Características:**
- Latência < 200ms (P99)
- Timeout 30 segundos
- Circuit breaker ativo
- Retry automático com backoff

#### 2. Mudanças de Estado (Eventos)

Usadas para notificar que algo mudou.

**Padrão:**
```
Módulo A → Message Broker → Módulos B, C, D
```

**Exemplos:**
- StudyCreated
- StudyRouted
- ReportGenerated
- PhysicianUpdated

**Características:**
- Entrega garantida
- Processamento assíncrono
- Múltiplos consumidores
- Idempotência garantida

---

## Arquitetura

### Componentes

```
┌─────────────────────────────────────────────────┐
│              VOXEL HUB (Orquestrador)           │
│  ┌───────────────────────────────────────────┐  │
│  │ API Gateway                               │  │
│  │ - Roteamento de requisições               │  │
│  │ - Autenticação/Autorização                │  │
│  │ - Rate Limiting                           │  │
│  │ - Validação de Input                      │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ Event Bus                                 │  │
│  │ - Publicação de eventos                   │  │
│  │ - Roteamento de eventos                   │  │
│  │ - Dead Letter Queue                       │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
         │                          │
         │ APIs REST/gRPC           │ Eventos
         │                          │
    ┌────▼─────┐              ┌────▼──────────┐
    │ Message  │              │ Message Broker │
    │ Broker   │              │ (RabbitMQ/     │
    │ (para    │              │  Kafka)        │
    │ eventos) │              └────┬──────────┘
    └─────────┘                    │
         │                         │
    ┌────┴────────────────────────┴────┐
    │                                   │
    ▼                                   ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│ PACS     │  │ Viewer   │  │ Routing  │
│ Module   │  │ Module   │  │ Module   │
└──────────┘  └──────────┘  └──────────┘
```

### Fluxo de Requisição Síncrona

```
1. Cliente envia requisição
   GET /api/v1/studies/{id}

2. VOXEL HUB recebe requisição
   - Autentica cliente
   - Autoriza acesso
   - Valida input
   - Gera trace ID

3. VOXEL HUB roteia para módulo
   GET http://pacs-module/studies/{id}
   Headers: X-Trace-ID, X-Tenant-ID, Authorization

4. PACS Module processa
   - Valida trace ID
   - Valida tenant
   - Busca dados
   - Registra em audit log

5. PACS Module retorna resposta
   HTTP 200 com dados

6. VOXEL HUB recebe resposta
   - Registra em audit log
   - Gera métrica de latência
   - Retorna para cliente

7. Cliente recebe resposta
```

### Fluxo de Evento Assíncrono

```
1. Módulo A executa operação
   Criar novo estudo

2. Módulo A publica evento
   POST /events
   {
     "type": "StudyCreated",
     "aggregateId": "study-123",
     "data": { ... }
   }

3. VOXEL HUB recebe evento
   - Valida schema
   - Registra em audit log
   - Publica em message broker

4. Message Broker distribui evento
   - Routing Module consome
   - Reporting Module consome
   - Viewer Module consome

5. Módulos processam evento
   - Routing: Roteia estudo
   - Reporting: Prepara laudo
   - Viewer: Indexa para busca

6. Cada módulo publica novo evento
   - StudyRouted
   - ReportPrepared
   - StudyIndexed

7. Eventos são propagados
   - Outros módulos consomem
   - Workflows são orquestrados
```

---

## Diagramas

### Diagrama de Sequência: Operação Síncrona

```mermaid
sequenceDiagram
    participant Client as Cliente
    participant VH as VOXEL HUB
    participant PACS as PACS Module
    participant Audit as Audit Log

    Client->>VH: GET /api/v1/studies/{id}
    VH->>VH: Autenticar
    VH->>VH: Autorizar
    VH->>VH: Gerar trace ID
    VH->>PACS: GET /studies/{id}<br/>(com trace ID)
    PACS->>PACS: Processar requisição
    PACS->>Audit: Registrar leitura
    PACS-->>VH: HTTP 200 com dados
    VH->>Audit: Registrar requisição
    VH-->>Client: HTTP 200 com dados
```

### Diagrama de Sequência: Operação Assíncrona

```mermaid
sequenceDiagram
    participant PACS as PACS Module
    participant VH as VOXEL HUB
    participant MB as Message Broker
    participant Routing as Routing Module
    participant Reporting as Reporting Module
    participant Audit as Audit Log

    PACS->>PACS: Criar estudo
    PACS->>VH: POST /events<br/>StudyCreated
    VH->>Audit: Registrar evento
    VH->>MB: Publicar StudyCreated
    MB->>Routing: StudyCreated
    MB->>Reporting: StudyCreated
    Routing->>Routing: Processar roteamento
    Routing->>VH: POST /events<br/>StudyRouted
    Reporting->>Reporting: Preparar laudo
    Reporting->>VH: POST /events<br/>ReportPrepared
    VH->>MB: Publicar StudyRouted
    VH->>MB: Publicar ReportPrepared
```

### Diagrama de Padrão de Retry

```mermaid
graph TD
    A["Requisição"] --> B["Enviar para Módulo"]
    B --> C{Sucesso?}
    C -->|Sim| D["Retornar Resposta"]
    C -->|Não| E{Tentativas < 3?}
    E -->|Sim| F["Aguardar Backoff<br/>2^n segundos"]
    F --> B
    E -->|Não| G["Circuit Breaker<br/>Aberto"]
    G --> H["Retornar Erro 503"]
```

---

## Casos de Uso

### Caso de Uso 1: Consultar Estudo

**Ator:** Médico  
**Fluxo:**

1. Médico solicita estudo
2. VOXEL HUB autentica e autoriza
3. VOXEL HUB roteia para PACS Module
4. PACS Module retorna dados
5. VOXEL HUB retorna para médico

**Características:**
- Síncrono
- Latência < 200ms
- Auditado

---

### Caso de Uso 2: Criar Estudo e Rotear

**Ator:** Sistema externo  
**Fluxo:**

1. Sistema cria estudo via VOXEL HUB
2. VOXEL HUB valida e roteia para PACS
3. PACS cria estudo e publica StudyCreated
4. VOXEL HUB publica evento em message broker
5. Routing Module consome evento
6. Routing Module roteia estudo
7. Routing Module publica StudyRouted
8. Outros módulos consomem eventos

**Características:**
- Assíncrono
- Múltiplos consumidores
- Auditado
- Rastreável

---

### Caso de Uso 3: Falha em Módulo

**Ator:** Sistema  
**Fluxo:**

1. Cliente solicita operação
2. VOXEL HUB roteia para módulo
3. Módulo não responde
4. Retry com backoff exponencial
5. Após 3 tentativas, circuit breaker abre
6. Retorna erro 503
7. Alerta é disparado

**Características:**
- Resiliente
- Rastreável
- Alertas automáticos

---

## Regras de Negócio

| # | Regra | Descrição |
|---|-------|-----------|
| RN1 | APIs Síncronas | Usadas apenas para consultas |
| RN2 | Eventos Assíncronos | Usados para mudanças de estado |
| RN3 | Idempotência | Todas as operações são idempotentes |
| RN4 | Retry Automático | Falhas são retentadas com backoff |
| RN5 | Circuit Breaker | Falhas em módulo abrem circuit breaker |
| RN6 | Timeout | Requisições têm timeout máximo |
| RN7 | Trace ID | Todas as requisições têm trace ID |
| RN8 | Auditoria | Todas as comunicações são auditadas |
| RN9 | Validação | Dados são validados contra modelo canônico |
| RN10 | Versionamento | APIs são versionadas |

---

## Dependências

### Dependências Internas

- **Constituição da Plataforma** (000_PLATFORM_PRINCIPLES.md)
- **ADR-001**: Arquitetura de Orquestração Centralizada
- **ADR-002**: Modelo Canônico de Dados
- **ADR-004**: Multi-Tenancy por Design
- **ADR-005**: Auditoria e Rastreabilidade Obrigatórias

### Dependências Externas

- **RabbitMQ** ou **Kafka**: Message Broker
- **Kong** ou **AWS API Gateway**: API Gateway
- **Prometheus**: Métricas
- **Jaeger** ou **Zipkin**: Traces Distribuídos

---

## Riscos e Mitigação

| # | Risco | Probabilidade | Impacto | Mitigação |
|---|-------|---------------|--------|-----------|
| R1 | Perda de eventos | Baixa | Crítico | Dead Letter Queue, reprocessamento |
| R2 | Duplicação de eventos | Média | Médio | Idempotência, deduplicação |
| R3 | Latência alta | Média | Médio | Cache, otimização, sharding |
| R4 | Consistência de dados | Média | Alto | Saga pattern, compensação |
| R5 | Cascata de falhas | Média | Crítico | Circuit breaker, timeout |
| R6 | Falta de rastreabilidade | Baixa | Alto | Trace ID, logging centralizado |
| R7 | Complexidade operacional | Média | Médio | Documentação, automação |

---

## Consequências

### Positivas

- ✅ **Desacoplamento**: Módulos são independentes
- ✅ **Resiliência**: Falhas em um módulo não afetam outros
- ✅ **Escalabilidade**: Fácil escalar horizontalmente
- ✅ **Rastreabilidade**: Todas as comunicações são rastreáveis
- ✅ **Auditoria**: Todas as operações são auditadas
- ✅ **Flexibilidade**: Permite evolução independente

### Negativas

- ❌ **Complexidade**: Arquitetura mais complexa
- ❌ **Consistência**: Consistência eventual, não imediata
- ❌ **Debugging**: Mais difícil debugar problemas distribuídos
- ❌ **Latência**: Latência adicional em operações síncronas
- ❌ **Operações**: Requer expertise em message brokers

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
- [ ] Implementar Message Broker
- [ ] Definir eventos canônicos
- [ ] Implementar retry policies

### Curto Prazo (Mês 1)

- [ ] Implementar circuit breaker
- [ ] Implementar idempotência
- [ ] Integrar primeiro módulo
- [ ] Testes de comunicação

### Médio Prazo (Trimestre 1)

- [ ] Integrar todos os módulos
- [ ] Testes de carga
- [ ] Testes de failover
- [ ] Documentação completa

### Longo Prazo (Ano 1)

- [ ] Otimizações de performance
- [ ] Evolução de padrões
- [ ] Consolidação de lições aprendidas

---

## Referências

| # | Referência | URL |
|---|-----------|-----|
| [1] | Event-Driven Architecture | https://www.nginx.com/blog/event-driven-architecture/ |
| [2] | Saga Pattern | https://microservices.io/patterns/data/saga.html |
| [3] | Circuit Breaker Pattern | https://martinfowler.com/bliki/CircuitBreaker.html |
| [4] | Idempotency | https://en.wikipedia.org/wiki/Idempotence |
| [5] | RabbitMQ | https://www.rabbitmq.com/ |
| [6] | Apache Kafka | https://kafka.apache.org/ |
| [7] | OpenTelemetry | https://opentelemetry.io/ |
| [8] | REST API Best Practices | https://restfulapi.net/ |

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

> **Relacionado:** [000_PLATFORM_PRINCIPLES.md](../000_PLATFORM_PRINCIPLES.md) | [ADR-001](./ADR-001-central-orchestration.md) | [ADR-002](./ADR-002-canonical-data-model.md) | [ADR-004](./ADR-004-multitenancy-by-design.md)
