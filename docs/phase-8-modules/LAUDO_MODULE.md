# LAUDO MODULE — Documentação Arquitetural

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

## Objetivo

O **Laudo Module** é responsável pela geração, edição, revisão e assinatura digital de laudos radiológicos. Integra-se com o Viewer para facilitar a escrita de laudos.

---

## Escopo

### Responsabilidades

- ✅ Criar laudos
- ✅ Editar laudos
- ✅ Revisar laudos
- ✅ Assinar digitalmente
- ✅ Gerar PDF
- ✅ Histórico de versões
- ✅ Templates de laudos

### Não Responsável

- ❌ Visualização de imagens (Viewer Module)
- ❌ Armazenamento de imagens (PACS Module)
- ❌ Análise com IA (IA Module)

---

## Requisitos

### Requisitos Funcionais

| # | Requisito |
|---|-----------|
| RF1 | Criar novo laudo |
| RF2 | Editar laudo em draft |
| RF3 | Submeter para revisão |
| RF4 | Revisar laudo |
| RF5 | Assinar digitalmente |
| RF6 | Gerar PDF |
| RF7 | Histórico de versões |
| RF8 | Templates de laudos |

### Requisitos Não-Funcionais

| # | Requisito | Alvo |
|---|-----------|------|
| RNF1 | Tempo de assinatura | < 5 segundos |
| RNF2 | Tempo de geração PDF | < 10 segundos |
| RNF3 | Disponibilidade | 99.9% |
| RNF4 | Conformidade | LGPD, HIPAA |

---

## Arquitetura

```mermaid
graph TB
    subgraph "Laudo Module"
        EDITOR["Editor<br/>Rich Text"]
        SERVICE["Laudo Service"]
        SIGNER["Digital Signer"]
        PDF["PDF Generator"]
    end
    
    subgraph "Backend"
        API["REST API"]
        DB["Banco de Dados"]
    end
    
    subgraph "Integrações"
        VIEWER["Viewer Module"]
        PORTAL["Portal Module"]
        EMAIL["Email Service"]
    end
    
    EDITOR --> SERVICE
    SERVICE --> API
    API --> DB
    API --> SIGNER
    SIGNER --> PDF
    PDF --> EMAIL
    VIEWER --> EDITOR
    EMAIL --> PORTAL
    
    style EDITOR fill:#87CEEB
    style SERVICE fill:#FFD700
    style SIGNER fill:#FFD700
    style PDF fill:#FFD700
    style API fill:#FFD700
```

---

## APIs

### POST /api/v1/reports

Criar novo laudo:

```json
{
  "study_id": "study-001",
  "title": "Tomografia de Tórax",
  "findings": "Presença de nódulo pulmonar...",
  "impression": "Nódulo suspeito",
  "recommendations": "Seguimento em 3 meses"
}
```

### PUT /api/v1/reports/{id}

Editar laudo:

```json
{
  "findings": "Achados atualizados...",
  "impression": "Impressão atualizada"
}
```

### POST /api/v1/reports/{id}/submit-for-review

Submeter para revisão:

```json
{}
```

### POST /api/v1/reports/{id}/sign

Assinar digitalmente:

```json
{
  "certificate": "-----BEGIN CERTIFICATE-----...",
  "signature": "signature_value"
}
```

### GET /api/v1/reports/{id}/pdf

Obter PDF:

```
GET /api/v1/reports/report-001/pdf

Response: PDF binary
```

---

## Eventos

### report.created

Disparado quando laudo é criado:

```json
{
  "event_type": "report.created",
  "report_id": "report-001",
  "study_id": "study-001",
  "created_by": "user-001"
}
```

### report.signed

Disparado quando laudo é assinado:

```json
{
  "event_type": "report.signed",
  "report_id": "report-001",
  "signed_by": "user-001",
  "signed_at": "2026-07-17T15:30:00Z"
}
```

### report.delivered

Disparado quando laudo é entregue:

```json
{
  "event_type": "report.delivered",
  "report_id": "report-001",
  "delivered_to": "patient-001"
}
```

---

## Banco de Dados

### reports

```sql
CREATE TABLE reports (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  study_id CHAR(36) NOT NULL,
  radiologist_id CHAR(36) NOT NULL,
  title VARCHAR(255) NOT NULL,
  findings LONGTEXT NOT NULL,
  impression LONGTEXT NOT NULL,
  recommendations LONGTEXT,
  status VARCHAR(50) NOT NULL,
  signed_at TIMESTAMP,
  signed_by CHAR(36),
  certificate LONGTEXT,
  signature LONGTEXT,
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
  KEY idx_status (status)
);
```

### report_versions

```sql
CREATE TABLE report_versions (
  id CHAR(36) PRIMARY KEY,
  report_id CHAR(36) NOT NULL,
  version INT NOT NULL,
  findings LONGTEXT,
  impression LONGTEXT,
  changed_at TIMESTAMP,
  changed_by CHAR(36),
  
  KEY idx_report_id (report_id),
  FOREIGN KEY (report_id) REFERENCES reports(id)
);
```

---

## Segurança

- ✅ Autenticação JWT
- ✅ Autorização RBAC (radiologist, reviewer)
- ✅ Assinatura digital com certificado
- ✅ Criptografia de dados
- ✅ Auditoria completa

---

## Integrações

### Viewer Module

Integrar com viewer:

```
Laudo Module → Viewer Module
  ├─ Carregar imagens
  ├─ Mostrar anotações
  └─ Sincronizar seleção
```

### Portal Module

Entregar laudo:

```
Laudo Module → Portal Module
  ├─ Publicar laudo
  ├─ Notificar paciente
  └─ Disponibilizar download
```

---

## Workflows

### Workflow de Laudo

```
1. Radiologista cria laudo
2. Radiologista escreve achados
3. Radiologista submete para revisão
4. Revisor revisa
5. Revisor aprova ou rejeita
6. Radiologista assina digitalmente
7. Laudo é entregue ao paciente
```

---

## Próximos Passos

- [ ] Implementar editor rich text
- [ ] Implementar assinatura digital
- [ ] Implementar gerador de PDF
- [ ] Implementar templates

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [PACS_MODULE.md](./PACS_MODULE.md) | [VIEWER_MODULE.md](./VIEWER_MODULE.md)

> **Relacionado:** [PORTAL_MODULE.md](./PORTAL_MODULE.md) | [IA_MODULE.md](./IA_MODULE.md)
