# 006 - ESPECIFICAÇÃO DE INTEGRAÇÕES

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção  
**Classificação:** Especificação de Interface

---

## 📋 Índice

1. [Objetivo](#objetivo)
2. [Escopo](#escopo)
3. [Padrões de Saúde](#padrões-de-saúde)
4. [Visualizadores](#visualizadores)
5. [Sistemas Comerciais](#sistemas-comerciais)
6. [Infraestrutura](#infraestrutura)
7. [Próximos Passos](#próximos-passos)

---

## Objetivo

Definir as especificações completas de todas as integrações externas da plataforma VOXEL HUB, incluindo protocolos, endpoints, autenticação, payload, tratamento de erros e monitoramento.

---

## Escopo

Este documento especifica integrações com:

- **Padrões de Saúde:** HL7 v2.x, FHIR, DICOM
- **Visualizadores:** Orthanc, OHIF, Weasis
- **Sistemas Comerciais:** Philips, MV, Tasy, Epic, Cerner
- **Infraestrutura:** AWS, Azure, SMTP, WhatsApp

---

## Padrões de Saúde

### HL7 v2.x (Health Level 7)

**Objetivo:** Integração com HIS (Hospital Information System) e LIS (Laboratory Information System)

**Mensagens Suportadas:**

- **ADT (Admit, Discharge, Transfer)** — Movimentação de pacientes
- **ORM (Order)** — Pedidos de exame
- **ORU (Observation Result)** — Resultados de exame
- **MDM (Medical Document)** — Documentos médicos

**Exemplo ADT^A01 (Admit):**

```
MSH|^~\&|HIS|HOSPITAL|VOXEL|PACS|20260717143000||ADT^A01|MSG00001|P|2.5
EVN|A01|20260717143000|||TECH001
PID|1||MRN-2026-001234^^^HOSPITAL||Silva^João||19800515|M|||Rua das Flores, 123^São Paulo^SP^01234567^BR
PV1|1|I|RADIOLOGY^ROOM1^BED1|H|||DOCTOR001^Dr. Carlos Mendes|RADIOLOGIST001|RAD|
```

**Autenticação:** MLLP (Minimal Lower Layer Protocol) com TLS

**Tratamento de Erros:**

```
MSH|^~\&|VOXEL|PACS|HIS|HOSPITAL|20260717143100||ACK^A01|MSG00002|P|2.5
MSA|AE|MSG00001|Invalid MRN format
```

**Monitoramento:**

- Verificar conexão a cada 5 minutos
- Retry automático com backoff exponencial
- Dead letter queue para mensagens que falham

---

### FHIR (Fast Healthcare Interoperability Resources)

**Objetivo:** Integração moderna baseada em REST com padrão HL7

**Recursos Suportados:**

- **Patient** — Dados do paciente
- **Encounter** — Encontro clínico
- **DiagnosticReport** — Resultado de diagnóstico
- **Observation** — Observação clínica
- **ImagingStudy** — Estudo de imagem

**Exemplo Patient (JSON):**

```json
{
  "resourceType": "Patient",
  "id": "patient-001",
  "identifier": [
    {
      "system": "http://voxel-hub.com/mrn",
      "value": "MRN-2026-001234"
    }
  ],
  "name": [
    {
      "use": "official",
      "family": "Silva",
      "given": ["João"]
    }
  ],
  "gender": "male",
  "birthDate": "1980-05-15",
  "address": [
    {
      "use": "home",
      "line": ["Rua das Flores, 123"],
      "city": "São Paulo",
      "state": "SP",
      "postalCode": "01234567",
      "country": "BR"
    }
  ]
}
```

**Endpoints:**

- `GET /fhir/Patient/{id}` — Obter paciente
- `POST /fhir/Patient` — Criar paciente
- `GET /fhir/DiagnosticReport?subject=Patient/{id}` — Obter laudos

**Autenticação:** OAuth2 com Bearer Token

**Versão:** FHIR R4 (4.0.1)

---

### DICOM (Digital Imaging and Communications in Medicine)

**Objetivo:** Padrão internacional para imagens médicas

**Componentes:**

- **DICOM Network:** Comunicação entre equipamentos
- **DICOM Web:** APIs REST para DICOM
- **DICOM Storage:** Armazenamento de imagens

**DICOM Network (C-STORE):**

```
Equipamento → PACS (port 104)
- Association Request
- C-STORE Request (imagens)
- Association Release
```

**Configuração:**

```
Local AE Title: VOXEL-PACS
Remote AE Title: CT-SCANNER-01
IP Address: 192.168.1.100
Port: 104
```

**DICOM Web (DICOMweb):**

**Endpoints:**

- `GET /dicom-web/studies` — Listar estudos
- `GET /dicom-web/studies/{studyUID}/series` — Listar séries
- `GET /dicom-web/studies/{studyUID}/series/{seriesUID}/instances` — Listar instâncias
- `GET /dicom-web/studies/{studyUID}/series/{seriesUID}/instances/{instanceUID}/frames/{frameNumber}` — Obter frame

**Autenticação:** Bearer Token

---

## Visualizadores

### Orthanc

**Objetivo:** Servidor PACS open-source

**Integração:**

- **API REST:** Gerenciar estudos, séries, instâncias
- **DICOM Network:** Receber imagens
- **Web Viewer:** Visualizar imagens

**Endpoints Principais:**

```
GET /orthanc/patients — Listar pacientes
GET /orthanc/patients/{id} — Detalhes do paciente
GET /orthanc/studies — Listar estudos
GET /orthanc/studies/{id} — Detalhes do estudo
GET /orthanc/series/{id}/instances — Listar instâncias
POST /orthanc/tools/find — Buscar estudos
```

**Autenticação:** Basic Auth ou Bearer Token

**Sincronização:**

- Webhook quando novo estudo é importado
- Sincronizar metadados para VOXEL
- Sincronizar status de processamento

**Exemplo Webhook:**

```json
{
  "event": "StudyStored",
  "study_id": "a1b2c3d4e5f6g7h8",
  "patient_id": "p1q2r3s4t5u6v7w8",
  "study_date": "2026-07-17",
  "modality": "CT",
  "instance_count": 256
}
```

---

### OHIF (Open Health Imaging Foundation) Viewer

**Objetivo:** Visualizador web de imagens DICOM

**Integração:**

- **Embedding:** Integrar viewer em VOXEL
- **API:** Controlar viewer programaticamente
- **Plugins:** Estender funcionalidade

**URL de Acesso:**

```
https://ohif.voxel-hub.com/viewer?studyInstanceUIDs=1.2.840.113619.2.408.2.1.1.1.1.1
```

**Configuração (JSON):**

```json
{
  "dataSources": [
    {
      "friendlyName": "VOXEL PACS",
      "type": "dicomweb",
      "configuration": {
        "url": "https://pacs.voxel-hub.com/dicom-web"
      }
    }
  ],
  "extensions": [],
  "modes": ["viewer"]
}
```

---

### Weasis

**Objetivo:** Visualizador DICOM web multiplataforma

**Integração:**

- **Applet:** Integrar em página web
- **API:** Controlar via JavaScript
- **Plugins:** Estender funcionalidade

**URL de Acesso:**

```
https://weasis.voxel-hub.com/weasis?studyUID=1.2.840.113619.2.408.2.1.1.1.1.1
```

---

## Sistemas Comerciais

### Philips PACS

**Objetivo:** Integração com PACS Philips

**Protocolo:** DICOM Network + REST API

**Endpoints:**

- `GET /api/studies` — Listar estudos
- `POST /api/studies/{id}/export` — Exportar estudo
- `GET /api/studies/{id}/images` — Listar imagens

**Autenticação:** OAuth2

**Sincronização:**

- Importar estudos novos
- Sincronizar status
- Exportar laudos

---

### MV (Sistema de Gestão)

**Objetivo:** Integração com Sistema MV

**Protocolo:** HL7 v2.x + REST API

**Mensagens:**

- ADT (Admit/Discharge/Transfer)
- ORM (Order Management)
- ORU (Observation Result)

**Endpoints:**

- `POST /api/orders` — Receber pedidos
- `POST /api/results` — Enviar resultados

**Autenticação:** API Key

---

### Tasy (Sistema Hospitalar)

**Objetivo:** Integração com Sistema Tasy

**Protocolo:** HL7 v2.x + REST API

**Fluxo:**

1. Tasy envia pedido de exame (ORM)
2. VOXEL recebe e cria estudo
3. Radiologista analisa e cria laudo
4. VOXEL envia resultado (ORU)
5. Tasy recebe e atualiza prontuário

**Autenticação:** Certificado digital (A1/A3)

---

### Epic

**Objetivo:** Integração com Sistema Epic

**Protocolo:** HL7 v2.x + FHIR + REST API

**Endpoints FHIR:**

- `GET /fhir/Patient/{id}` — Obter paciente
- `GET /fhir/DiagnosticReport?subject=Patient/{id}` — Obter laudos
- `POST /fhir/DiagnosticReport` — Criar laudo

**Autenticação:** OAuth2 (SMART on FHIR)

---

### Cerner

**Objetivo:** Integração com Sistema Cerner

**Protocolo:** HL7 v2.x + FHIR + REST API

**Similar a Epic, com endpoints FHIR**

---

## Infraestrutura

### AWS (Amazon Web Services)

**Serviços Utilizados:**

1. **S3 (Simple Storage Service)**
   - Armazenar imagens DICOM
   - Backup de dados
   - Arquivos de auditoria

2. **RDS (Relational Database Service)**
   - Banco de dados MySQL
   - Backup automático
   - Multi-AZ para alta disponibilidade

3. **EC2 (Elastic Compute Cloud)**
   - Servidores de aplicação
   - Auto-scaling
   - Load balancing

4. **CloudFront**
   - CDN para distribuição de conteúdo
   - Cache de imagens
   - Aceleração global

5. **CloudWatch**
   - Monitoramento de logs
   - Métricas
   - Alertas

**Configuração:**

```json
{
  "s3_bucket": "voxel-pacs-images",
  "s3_region": "us-east-1",
  "rds_endpoint": "voxel-db.xxxxx.us-east-1.rds.amazonaws.com",
  "ec2_instance_type": "t3.xlarge",
  "cloudfront_domain": "d12345.cloudfront.net"
}
```

**Autenticação:** IAM Roles

---

### Azure (Microsoft Azure)

**Serviços Utilizados:**

1. **Blob Storage**
   - Armazenar imagens DICOM
   - Backup de dados

2. **SQL Database**
   - Banco de dados SQL Server
   - Backup automático
   - Geo-replicação

3. **App Service**
   - Hospedagem de aplicação
   - Auto-scaling
   - Staging slots

4. **CDN**
   - Distribuição de conteúdo
   - Cache de imagens

5. **Application Insights**
   - Monitoramento
   - Análise de performance
   - Alertas

**Configuração:**

```json
{
  "storage_account": "voxelpacs",
  "container": "dicom-images",
  "sql_server": "voxel-db.database.windows.net",
  "app_service": "voxel-hub-api",
  "region": "eastus"
}
```

**Autenticação:** Azure AD

---

### SMTP (Email)

**Objetivo:** Enviar notificações por email

**Configuração:**

```json
{
  "host": "smtp.gmail.com",
  "port": 587,
  "username": "noreply@voxel-hub.com",
  "password": "encrypted_password",
  "from": "VOXEL HUB <noreply@voxel-hub.com>",
  "tls": true
}
```

**Tipos de Email:**

- Notificação de estudo atribuído
- Notificação de laudo pronto
- Alerta de erro
- Relatório de SLA

**Exemplo:**

```
To: carlos.mendes@hospitalcentral.com.br
Subject: Novo estudo atribuído: Tomografia de Tórax
Body: 
  Novo estudo foi atribuído para você.
  Paciente: João Silva (MRN-2026-001234)
  Modalidade: Tomografia de Tórax
  Prioridade: URGENT
  SLA: 1 hora
  Link: https://voxel-hub.com/studies/550e8400-e29b-41d4-a716-446655440030
```

---

### WhatsApp

**Objetivo:** Enviar notificações por WhatsApp

**Provedor:** Twilio ou similar

**Configuração:**

```json
{
  "provider": "twilio",
  "account_sid": "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "auth_token": "encrypted_token",
  "from_number": "+5511999999999"
}
```

**Tipos de Mensagem:**

- Alerta de estudo crítico
- Notificação de laudo pronto
- Alerta de erro crítico

**Exemplo:**

```
VOXEL HUB: Novo estudo crítico atribuído!
Paciente: João Silva (MRN-2026-001234)
Modalidade: Tomografia de Tórax
Prioridade: STAT
Clique aqui: https://voxel-hub.com/studies/550e8400-e29b-41d4-a716-446655440030
```

---

## Próximos Passos

### Imediato

- [ ] Implementar integrações HL7
- [ ] Implementar integrações FHIR
- [ ] Implementar integrações DICOM

### Curto Prazo

- [ ] Integrar com Orthanc
- [ ] Integrar com OHIF
- [ ] Integrar com sistemas comerciais

### Médio Prazo

- [ ] Adicionar novas integrações conforme necessário
- [ ] Monitorar integrações
- [ ] Otimizar performance

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [001_CANONICAL_DATA_MODEL.md](./001_CANONICAL_DATA_MODEL.md) | [003_API_CONTRACT.md](./003_API_CONTRACT.md) | [005_SECURITY_MODEL.md](./005_SECURITY_MODEL.md)

> **Relacionado:** [007_PLUGIN_SDK.md](./007_PLUGIN_SDK.md)
