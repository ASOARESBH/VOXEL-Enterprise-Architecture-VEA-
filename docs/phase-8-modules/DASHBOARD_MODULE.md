# DASHBOARD MODULE — Documentação Arquitetural

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

## Objetivo

O **Dashboard Module** fornece visualização de métricas, KPIs e analytics da plataforma. Permite gerentes, administradores e radiologistas monitorarem performance e qualidade.

---

## Escopo

### Responsabilidades

- ✅ Dashboards de performance
- ✅ Dashboards de qualidade
- ✅ KPIs em tempo real
- ✅ Relatórios customizáveis
- ✅ Alertas automáticos
- ✅ Exportação de dados
- ✅ Análise histórica

### Não Responsável

- ❌ Coleta de dados (outros módulos)
- ❌ Armazenamento de imagens (PACS Module)

---

## Requisitos

### Requisitos Funcionais

| # | Requisito |
|---|-----------|
| RF1 | Dashboard de performance (TAT, throughput) |
| RF2 | Dashboard de qualidade (SLA compliance) |
| RF3 | Dashboard de IA (acurácia, cobertura) |
| RF4 | KPIs em tempo real |
| RF5 | Relatórios customizáveis |
| RF6 | Alertas automáticos |
| RF7 | Exportação de dados (CSV, Excel, PDF) |
| RF8 | Análise histórica (tendências) |

---

## Arquitetura

```mermaid
graph TB
    subgraph "Dashboard Module"
        UI["Dashboard UI<br/>React/Vue"]
        API["REST API"]
        CACHE["Cache Layer"]
        AGGREGATOR["Data Aggregator"]
    end
    
    subgraph "Backend"
        METRICS["Metrics DB<br/>Prometheus"]
        LOGS["Logs<br/>ELK"]
        BUSINESS_DB["Business DB"]
    end
    
    UI --> API
    API --> CACHE
    CACHE --> AGGREGATOR
    AGGREGATOR --> METRICS
    AGGREGATOR --> LOGS
    AGGREGATOR --> BUSINESS_DB
    
    style UI fill:#87CEEB
    style API fill:#FFD700
    style CACHE fill:#FFD700
    style AGGREGATOR fill:#FFD700
```

---

## APIs

### GET /api/v1/dashboard/kpis

Obter KPIs em tempo real:

```json
{
  "studies_today": 150,
  "studies_completed": 145,
  "average_tat_minutes": 45,
  "sla_compliance_percent": 98.5,
  "ai_coverage_percent": 92.0,
  "ai_accuracy_percent": 96.2
}
```

### GET /api/v1/dashboard/performance

Obter métricas de performance:

```json
{
  "period": "today",
  "studies": 150,
  "series": 750,
  "instances": 18000,
  "average_tat_minutes": 45,
  "p95_tat_minutes": 120,
  "p99_tat_minutes": 180,
  "throughput_per_hour": 25
}
```

### GET /api/v1/dashboard/sla

Obter compliance de SLA:

```json
{
  "total_studies": 1000,
  "on_time": 985,
  "late": 15,
  "compliance_percent": 98.5,
  "by_modality": {
    "CT": 99.2,
    "MR": 98.5,
    "US": 97.8
  }
}
```

---

## Eventos

### dashboard.accessed

Disparado quando dashboard é acessado:

```json
{
  "event_type": "dashboard.accessed",
  "user_id": "user-001",
  "dashboard_type": "performance",
  "accessed_at": "2026-07-17T14:30:00Z"
}
```

### alert.triggered

Disparado quando alerta é acionado:

```json
{
  "event_type": "alert.triggered",
  "alert_id": "alert-001",
  "type": "sla_breach",
  "severity": "high",
  "message": "SLA breached for study study-001"
}
```

---

## Banco de Dados

### dashboard_metrics

```sql
CREATE TABLE dashboard_metrics (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  metric_name VARCHAR(100) NOT NULL,
  metric_value DECIMAL(10,2) NOT NULL,
  period VARCHAR(50) NOT NULL,
  recorded_at TIMESTAMP,
  
  KEY idx_tenant_id (tenant_id),
  KEY idx_metric_name (metric_name),
  KEY idx_recorded_at (recorded_at)
);
```

### dashboard_alerts

```sql
CREATE TABLE dashboard_alerts (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  alert_type VARCHAR(50) NOT NULL,
  severity VARCHAR(20) NOT NULL,
  message TEXT NOT NULL,
  triggered_at TIMESTAMP,
  resolved_at TIMESTAMP,
  
  KEY idx_tenant_id (tenant_id),
  KEY idx_alert_type (alert_type),
  KEY idx_triggered_at (triggered_at)
);
```

---

## Segurança

- ✅ Autenticação JWT
- ✅ Autorização RBAC (admin, manager, radiologist)
- ✅ Criptografia TLS
- ✅ Auditoria de acesso

---

## Integrações

### Prometheus

Coletar métricas:

```
Dashboard Module ← Prometheus
  ├─ Métricas de CPU
  ├─ Métricas de memória
  ├─ Métricas de rede
  └─ Métricas customizadas
```

### ELK Stack

Coletar logs:

```
Dashboard Module ← ELK
  ├─ Logs de aplicação
  ├─ Logs de erro
  └─ Logs de auditoria
```

---

## Workflows

### Workflow de Dashboard

```
1. Usuário acessa dashboard
2. Dashboard carrega KPIs
3. Dashboard carrega métricas
4. Dashboard exibe gráficos
5. Usuário filtra dados
6. Dashboard atualiza em tempo real
```

---

## Próximos Passos

- [ ] Integrar Prometheus
- [ ] Integrar ELK Stack
- [ ] Implementar dashboards
- [ ] Implementar alertas

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** Todos os módulos

> **Relacionado:** [ROUTING_MODULE.md](./ROUTING_MODULE.md)
