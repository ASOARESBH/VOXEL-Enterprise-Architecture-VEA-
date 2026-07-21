# VIEWER MODULE — Documentação Arquitetural

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

## Objetivo

O **Viewer Module** é responsável pela visualização de imagens DICOM. Fornece interface web moderna para radiologistas analisarem imagens com ferramentas de medição, anotação e comparação.

---

## Escopo

### Responsabilidades

- ✅ Exibir imagens DICOM
- ✅ Ferramentas de medição
- ✅ Ferramentas de anotação
- ✅ Comparação com exames anteriores
- ✅ Sincronização com PACS
- ✅ Suporte multi-monitor
- ✅ Performance otimizada

### Não Responsável

- ❌ Armazenamento de imagens (PACS Module)
- ❌ Geração de laudos (Laudo Module)
- ❌ Análise com IA (IA Module)

---

## Requisitos

### Requisitos Funcionais

| # | Requisito |
|---|-----------|
| RF1 | Exibir imagens DICOM em tempo real |
| RF2 | Ferramentas de medição (distância, ângulo, área) |
| RF3 | Ferramentas de anotação (texto, setas, círculos) |
| RF4 | Comparação com exames anteriores (side-by-side) |
| RF5 | Sincronização automática com PACS |
| RF6 | Suporte para múltiplos formatos (DICOM, JPEG, PNG) |
| RF7 | Exportar imagens com anotações |
| RF8 | Histórico de anotações |

### Requisitos Não-Funcionais

| # | Requisito | Alvo |
|---|-----------|------|
| RNF1 | Latência de carregamento | < 2 segundos |
| RNF2 | FPS de visualização | > 30 FPS |
| RNF3 | Suporte de navegadores | Chrome, Firefox, Safari, Edge |
| RNF4 | Responsividade | Funciona em tablets |
| RNF5 | Zoom máximo | 8x |

---

## Arquitetura

```mermaid
graph TB
    subgraph "Frontend"
        UI["Web UI<br/>React/Vue"]
        TOOLS["Ferramentas<br/>Medição/Anotação"]
        CANVAS["Canvas<br/>Renderização"]
    end
    
    subgraph "Viewer Module"
        API["REST API"]
        CACHE["Cache Manager"]
        SYNC["Sync Manager"]
    end
    
    subgraph "Backend"
        PACS["PACS Module"]
        DB["Banco de Dados"]
    end
    
    UI --> TOOLS
    TOOLS --> CANVAS
    CANVAS --> API
    API --> CACHE
    CACHE --> PACS
    API --> SYNC
    SYNC --> DB
    
    style UI fill:#87CEEB
    style TOOLS fill:#87CEEB
    style CANVAS fill:#87CEEB
    style API fill:#FFD700
    style CACHE fill:#FFD700
    style SYNC fill:#FFD700
```

---

## APIs

### GET /api/v1/viewer/studies/{id}

Obter estudo para visualização:

```json
{
  "id": "study-001",
  "patient_id": "patient-123",
  "modality": "CT",
  "series": [
    {
      "id": "series-001",
      "series_number": 1,
      "instance_count": 256
    }
  ]
}
```

### GET /api/v1/viewer/series/{id}/instances

Listar instâncias para visualização:

```json
{
  "data": [
    {
      "id": "instance-001",
      "instance_number": 1,
      "url": "/dicom-web/instances/instance-001"
    }
  ]
}
```

### POST /api/v1/viewer/annotations

Salvar anotações:

```json
{
  "instance_id": "instance-001",
  "annotations": [
    {
      "type": "measurement",
      "tool": "distance",
      "points": [[100, 100], [200, 200]],
      "value": 141.4,
      "unit": "mm"
    }
  ]
}
```

---

## Eventos

### viewer.opened

Disparado quando viewer é aberto:

```json
{
  "event_type": "viewer.opened",
  "study_id": "study-001",
  "user_id": "user-001",
  "opened_at": "2026-07-17T14:30:00Z"
}
```

### annotation.created

Disparado quando anotação é criada:

```json
{
  "event_type": "annotation.created",
  "annotation_id": "anno-001",
  "instance_id": "instance-001",
  "type": "measurement"
}
```

---

## Banco de Dados

### annotations

```sql
CREATE TABLE annotations (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  instance_id CHAR(36) NOT NULL,
  user_id CHAR(36) NOT NULL,
  type VARCHAR(50) NOT NULL,
  tool VARCHAR(50) NOT NULL,
  data JSON NOT NULL,
  created_at TIMESTAMP,
  created_by CHAR(36),
  updated_at TIMESTAMP,
  updated_by CHAR(36),
  version INT,
  trace_id CHAR(36),
  correlation_id CHAR(36),
  
  KEY idx_tenant_id (tenant_id),
  KEY idx_instance_id (instance_id),
  KEY idx_user_id (user_id)
);
```

---

## Segurança

- ✅ Autenticação JWT
- ✅ Autorização RBAC (radiologist, viewer)
- ✅ Criptografia TLS
- ✅ Auditoria de acesso

---

## Integrações

### OHIF Viewer

Usar OHIF como base:

```
Viewer Module → OHIF Viewer
  ├─ Integrar componentes
  ├─ Customizar UI
  └─ Adicionar plugins
```

### PACS Module

Recuperar imagens:

```
Viewer Module → PACS Module
  ├─ GET /studies
  ├─ GET /series
  └─ GET /instances
```

---

## Workflows

### Workflow de Visualização

```
1. Radiologista abre estudo
2. Viewer carrega imagens do PACS
3. Radiologista navega entre imagens
4. Radiologista usa ferramentas
5. Radiologista salva anotações
6. Viewer sincroniza com banco
```

---

## Próximos Passos

- [ ] Integrar OHIF Viewer
- [ ] Implementar ferramentas
- [ ] Implementar cache
- [ ] Otimizar performance

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [PACS_MODULE.md](./PACS_MODULE.md)

> **Relacionado:** [LAUDO_MODULE.md](./LAUDO_MODULE.md)
