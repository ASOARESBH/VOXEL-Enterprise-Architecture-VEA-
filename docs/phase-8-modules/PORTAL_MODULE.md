# PORTAL MODULE — Documentação Arquitetural

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

## Objetivo

O **Portal Module** fornece interface para pacientes acessarem seus exames, laudos e resultados. Também permite que médicos acessem informações de seus pacientes.

---

## Escopo

### Responsabilidades

- ✅ Portal do paciente
- ✅ Portal do médico
- ✅ Visualização de laudos
- ✅ Download de documentos
- ✅ Histórico de exames
- ✅ Notificações
- ✅ Agendamento de exames

### Não Responsável

- ❌ Armazenamento de imagens (PACS Module)
- ❌ Geração de laudos (Laudo Module)
- ❌ Análise com IA (IA Module)

---

## Requisitos

### Requisitos Funcionais

| # | Requisito |
|---|-----------|
| RF1 | Paciente visualiza seus exames |
| RF2 | Paciente visualiza seus laudos |
| RF3 | Paciente faz download de documentos |
| RF4 | Paciente recebe notificações |
| RF5 | Médico visualiza exames de seus pacientes |
| RF6 | Médico agencia exames |
| RF7 | Autenticação segura |
| RF8 | Conformidade LGPD |

---

## Arquitetura

```mermaid
graph TB
    subgraph "Portal Module"
        PATIENT["Portal Paciente"]
        DOCTOR["Portal Médico"]
        AUTH["Autenticação"]
        API["REST API"]
    end
    
    subgraph "Backend"
        LAUDO["Laudo Module"]
        PACS["PACS Module"]
        DB["Banco de Dados"]
    end
    
    PATIENT --> AUTH
    DOCTOR --> AUTH
    AUTH --> API
    API --> LAUDO
    API --> PACS
    API --> DB
    
    style PATIENT fill:#87CEEB
    style DOCTOR fill:#87CEEB
    style AUTH fill:#FFD700
    style API fill:#FFD700
```

---

## APIs

### GET /api/v1/portal/patients/{id}/studies

Listar exames do paciente:

```json
{
  "data": [
    {
      "id": "study-001",
      "modality": "CT",
      "study_date": "2026-07-17",
      "status": "completed",
      "report_available": true
    }
  ]
}
```

### GET /api/v1/portal/studies/{id}/report

Obter laudo:

```json
{
  "id": "report-001",
  "title": "Tomografia de Tórax",
  "findings": "...",
  "impression": "...",
  "signed_at": "2026-07-17T15:30:00Z"
}
```

### GET /api/v1/portal/studies/{id}/report/pdf

Download de PDF:

```
GET /api/v1/portal/studies/study-001/report/pdf

Response: PDF binary
```

---

## Eventos

### patient.accessed_portal

Disparado quando paciente acessa portal:

```json
{
  "event_type": "patient.accessed_portal",
  "patient_id": "patient-001",
  "accessed_at": "2026-07-17T14:30:00Z"
}
```

### report.viewed_by_patient

Disparado quando paciente visualiza laudo:

```json
{
  "event_type": "report.viewed_by_patient",
  "report_id": "report-001",
  "patient_id": "patient-001",
  "viewed_at": "2026-07-17T14:35:00Z"
}
```

---

## Banco de Dados

### patient_consents

```sql
CREATE TABLE patient_consents (
  id CHAR(36) PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  patient_id CHAR(36) NOT NULL,
  consent_type VARCHAR(50) NOT NULL,
  granted BOOLEAN NOT NULL,
  granted_at TIMESTAMP,
  created_at TIMESTAMP,
  
  KEY idx_tenant_id (tenant_id),
  KEY idx_patient_id (patient_id)
);
```

---

## Segurança

- ✅ Autenticação forte (MFA)
- ✅ Autorização (paciente vê apenas seus dados)
- ✅ Criptografia TLS
- ✅ Conformidade LGPD
- ✅ Consentimento do paciente
- ✅ Direito de acesso/deleção

---

## Integrações

### Laudo Module

Recuperar laudos:

```
Portal Module → Laudo Module
  ├─ GET /reports
  ├─ GET /reports/{id}
  └─ GET /reports/{id}/pdf
```

### PACS Module

Recuperar imagens:

```
Portal Module → PACS Module
  ├─ GET /studies
  └─ GET /studies/{id}/series
```

---

## Workflows

### Workflow do Paciente

```
1. Paciente faz login
2. Portal carrega exames
3. Paciente visualiza laudo
4. Paciente faz download de PDF
5. Paciente recebe notificação
```

---

## Próximos Passos

- [ ] Implementar autenticação
- [ ] Implementar portal do paciente
- [ ] Implementar portal do médico
- [ ] Implementar conformidade LGPD

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [LAUDO_MODULE.md](./LAUDO_MODULE.md) | [PACS_MODULE.md](./PACS_MODULE.md)

> **Relacionado:** [IA_MODULE.md](./IA_MODULE.md)
