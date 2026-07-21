# ROUTING MODULE — Documentação Arquitetural

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

## Objetivo

O **Routing Module** é responsável pelo roteamento automático de estudos para radiologistas. Otimiza a distribuição de trabalho baseado em carga, especialidade e prioridade.

---

## Escopo

### Responsabilidades

- ✅ Roteamento automático de estudos
- ✅ Balanceamento de carga
- ✅ Roteamento por especialidade
- ✅ Roteamento por prioridade
- ✅ Roteamento por disponibilidade
- ✅ Histórico de roteamento
- ✅ Métricas de roteamento

### Não Responsável

- ❌ Armazenamento de imagens (PACS Module)
- ❌ Geração de laudos (Laudo Module)

---

## Requisitos

### Requisitos Funcionais

| # | Requisito |
|---|-----------|
| RF1 | Rotear estudos automaticamente |
| RF2 | Considerar especialidade do radiologista |
| RF3 | Considerar carga de trabalho |
| RF4 | Considerar prioridade do estudo |
| RF5 | Considerar disponibilidade |
| RF6 | Permitir roteamento manual |
| RF7 | Histórico de roteamento |
| RF8 | Métricas de roteamento |

### Requisitos Não-Funcionais

| # | Requisito | Alvo |
|---|-----------|------|
| RNF1 | Tempo de roteamento | < 1 segundo |
| RNF2 | Acurácia de roteamento | > 95% |
| RNF3 | Escalabilidade | 1.000+ estudos/hora |

---

## Arquitetura

```mermaid
graph TB
    subgraph "Routing Module"
        ORCHESTRATOR["Orchestrator"]
        MATCHER["Matcher<br/>Especialidade"]
        BALANCER["Load Balancer"]
        PRIORITIZER["Prioritizer"]
        ROUTER["Router"]
    end
    
    subgraph "Backend"
        API["REST API"]
        DB["Banco de Dados"]
        QUEUE["Job Queue"]
    end
    
    subgraph "Integrações"
        PACS["PACS Module"]
        WORKLIST["Worklist"]
    end
    
    PACS --> ORCHESTRATOR
    ORCHESTRATOR --> MATCHER
    MATCHER --> BALANCER
    BALANCER --> PRIORITIZER
    PRIORITIZER --> ROUTER
    ROUTER --> QUEUE
    QUEUE --> WORKLIST
    ROUTER --> API
    API --> DB
    
    style ORCHESTRATOR fill:#FFD700
    style MATCHER fill:#FFD700
    style BALANCER fill:#FFD700
    style PRIORITIZER fill:#FFD700
    style ROUTER fill:#FFD700
```

---

## APIs

### POST /api/v1/routing/route-study

Rotear estudo:

```json
{
  "study_id": "study-001",
  "modality": "CT",
  "priority": "routine",
  "preferred_specialties": ["cardiology", "general"]
}
```

Response:

```json
{
  "routing_id": "routing-001",
  "study_id": "study-001",
  "assigned_to": "user-001",
  "radiologist_name": "Dr. Carlos Mendes",
  "assigned_at": "2026-07-17T14:30:00Z",
  "reason": "Matched specialties and load balanced"
}
```

### GET /api/v1/routing/radiologists

Listar radiologistas disponíveis:

```json
{
  "data": [
    {
      "id": "user-001",
      "name": "Dr. Carlos Mendes",
      "specialties": ["cardiology", "general"],
      "current_workload": 5,
      "max_workload": 10,
      "availability": "available"
    }
  ]
}
```

---

## Eventos

### study.routed

Disparado quando estudo é roteado:

```json
{
  "event_type": "study.routed",
  "routing_id": "routing-001",
  "study_id": "study-001",
  "assigned_to": "user-001",
  "reason": "Matched specialties"
}
```

### routing.failed

Disparado quando roteamento falha:

```json
{
  "event_type": "routing.failed",
  "study_id": "study-001",
  "reason": "No available radiologists"
}
```

---

## Banco de Dados

### routings

```sql
CREATE TABLE routings (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  study_id CHAR(36) NOT NULL,
  radiologist_id CHAR(36) NOT NULL,
  modality VARCHAR(10) NOT NULL,
  priority VARCHAR(50) NOT NULL,
  reason VARCHAR(255),
  routed_at TIMESTAMP,
  created_at TIMESTAMP,
  created_by CHAR(36),
  updated_at TIMESTAMP,
  updated_by CHAR(36),
  version INT,
  trace_id CHAR(36),
  correlation_id CHAR(36),
  
  KEY idx_tenant_id (tenant_id),
  KEY idx_study_id (study_id),
  KEY idx_radiologist_id (radiologist_id),
  KEY idx_routed_at (routed_at)
);
```

### radiologist_specialties

```sql
CREATE TABLE radiologist_specialties (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  radiologist_id CHAR(36) NOT NULL,
  specialty VARCHAR(100) NOT NULL,
  level VARCHAR(50) NOT NULL,
  
  UNIQUE KEY uk_radiologist_specialty (radiologist_id, specialty),
  KEY idx_tenant_id (tenant_id),
  KEY idx_specialty (specialty)
);
```

---

## Algoritmo de Roteamento

### Passo 1: Filtrar por Especialidade

```
radiologists = filter(radiologists, specialty matches study.modality)
```

### Passo 2: Filtrar por Disponibilidade

```
radiologists = filter(radiologists, status == "available")
```

### Passo 3: Ordenar por Carga

```
radiologists = sort(radiologists, current_workload ASC)
```

### Passo 4: Considerar Prioridade

```
if study.priority == "STAT":
  radiologist = radiologists[0]  // Mais disponível
else:
  radiologist = radiologists[random(0, min(3, len(radiologists)))]
```

---

## Segurança

- ✅ Autenticação JWT
- ✅ Autorização RBAC
- ✅ Auditoria de roteamento
- ✅ Validação de entrada

---

## Integrações

### PACS Module

Receber estudos:

```
Routing Module ← PACS Module
  ├─ study.imported event
  ├─ Recuperar metadados
  └─ Iniciar roteamento
```

### Worklist

Atualizar worklist:

```
Routing Module → Worklist
  ├─ Adicionar estudo
  ├─ Notificar radiologista
  └─ Atualizar prioridade
```

---

## Workflows

### Workflow de Roteamento

```
1. Estudo é importado
2. Routing Module recebe evento
3. Routing Module filtra radiologistas
4. Routing Module seleciona melhor match
5. Routing Module atribui estudo
6. Routing Module notifica radiologista
7. Radiologista recebe no worklist
```

---

## Próximos Passos

- [ ] Implementar algoritmo de roteamento
- [ ] Implementar balanceamento de carga
- [ ] Implementar notificações
- [ ] Implementar métricas

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [PACS_MODULE.md](./PACS_MODULE.md)

> **Relacionado:** [DASHBOARD_MODULE.md](./DASHBOARD_MODULE.md)
