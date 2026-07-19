# 005 - MODELO DE SEGURANÇA

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção  
**Classificação:** Especificação de Implementação

---

## 📋 Índice

1. [Objetivo](#objetivo)
2. [Escopo](#escopo)
3. [Contexto](#contexto)
4. [Princípios de Segurança](#princípios-de-segurança)
5. [Autenticação](#autenticação)
6. [Autorização](#autorização)
7. [Criptografia](#criptografia)
8. [Conformidade](#conformidade)
9. [Auditoria](#auditoria)
10. [Próximos Passos](#próximos-passos)

---

## Objetivo

Definir o modelo completo de segurança da plataforma VOXEL HUB, especificando autenticação, autorização, criptografia, conformidade regulatória e auditoria, garantindo proteção de dados sensíveis de saúde.

---

## Escopo

Este documento especifica:

- Autenticação (JWT, OAuth2, Refresh Token, MFA)
- Autorização (RBAC, ABAC)
- Criptografia (PKI, Key Rotation, Encryption at rest/in transit)
- Conformidade (LGPD, HIPAA)
- Auditoria (Audit logging, HMAC)

---

## Contexto

Segurança é um **requisito obrigatório, não opcional**. A plataforma VOXEL HUB processa dados sensíveis de saúde que requerem proteção máxima.

**Princípio Fundamental:** Defense in depth — múltiplas camadas de segurança.

---

## Princípios de Segurança

### 1. Confidencialidade

- Dados em trânsito criptografados (TLS 1.3+)
- Dados em repouso criptografados (AES-256)
- Acesso baseado em roles

### 2. Integridade

- HMAC para verificação de integridade
- Assinatura digital para documentos
- Versionamento de dados

### 3. Disponibilidade

- Redundância de sistemas
- Backup automático
- Disaster recovery

### 4. Não-Repudiação

- Assinatura digital com certificado
- Auditoria completa
- Rastreabilidade de ações

### 5. Autenticidade

- JWT com assinatura
- MFA para usuários críticos
- Validação de origem

---

## Autenticação

### JWT (JSON Web Token)

**Fluxo:**

```
1. Usuário envia email + senha
2. Sistema valida credenciais
3. Sistema gera JWT com claims
4. Usuário recebe JWT + Refresh Token
5. Usuário envia JWT em cada requisição
6. Sistema valida JWT
```

**Estrutura JWT:**

```
Header.Payload.Signature
```

**Header:**
```json
{
  "alg": "HS256",
  "typ": "JWT",
  "kid": "key_id_2026_07"
}
```

**Payload:**
```json
{
  "sub": "550e8400-e29b-41d4-a716-446655440070",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "carlos.mendes@hospitalcentral.com.br",
  "role": "radiologist",
  "permissions": ["read:studies", "write:reports", "sign:reports"],
  "iat": 1626541200,
  "exp": 1626627600,
  "iss": "voxel-hub",
  "aud": "voxel-hub-api"
}
```

**Signature:**
```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret
)
```

**Validade:** 4 horas

**Algoritmo:** HS256 (HMAC SHA-256) ou RS256 (RSA SHA-256)

### Refresh Token

**Objetivo:** Renovar JWT sem exigir nova autenticação

**Fluxo:**

```
1. JWT expira
2. Usuário envia Refresh Token
3. Sistema valida Refresh Token
4. Sistema gera novo JWT
5. Usuário recebe novo JWT + novo Refresh Token
```

**Validade:** 30 dias

**Armazenamento:** Banco de dados (hash)

**Rotação:** A cada uso, novo Refresh Token é gerado

### Multi-Factor Authentication (MFA)

**Obrigatório para:**
- Radiologistas
- Administradores
- Gerentes

**Métodos Suportados:**

1. **TOTP (Time-based One-Time Password)**
   - Aplicativos: Google Authenticator, Authy
   - Código de 6 dígitos válido por 30 segundos
   - Backup codes para recuperação

2. **SMS**
   - Código de 6 dígitos enviado por SMS
   - Válido por 5 minutos
   - Máximo 3 tentativas

3. **Email**
   - Link de confirmação enviado por email
   - Válido por 15 minutos
   - Máximo 3 tentativas

**Fluxo MFA:**

```
1. Usuário envia email + senha
2. Sistema valida credenciais
3. Sistema exige MFA
4. Usuário envia código MFA
5. Sistema valida código
6. Sistema gera JWT
```

### OAuth2

**Suporte para login com provedores externos:**

- Google
- Microsoft
- Apple

**Fluxo OAuth2 (Authorization Code):**

```
1. Usuário clica "Login com Google"
2. Redireciona para Google
3. Usuário autoriza acesso
4. Google redireciona com código
5. Sistema troca código por token
6. Sistema cria/atualiza usuário
7. Sistema gera JWT
```

---

## Autorização

### RBAC (Role-Based Access Control)

**Roles:**

| Role | Permissões |
|------|-----------|
| `admin` | Todas as operações |
| `radiologist` | Ler estudos, criar/assinar laudos, gerenciar worklist |
| `technician` | Criar estudos, gerenciar pacientes, importar |
| `manager` | Gerenciar usuários, relatórios, SLAs |
| `viewer` | Apenas leitura |

**Exemplo de Permissões:**

```json
{
  "admin": [
    "create:users",
    "read:users",
    "update:users",
    "delete:users",
    "create:organizations",
    "read:organizations",
    "update:organizations",
    "delete:organizations"
  ],
  "radiologist": [
    "read:studies",
    "read:reports",
    "create:reports",
    "update:reports",
    "sign:reports",
    "read:worklist",
    "update:worklist"
  ],
  "technician": [
    "create:studies",
    "read:studies",
    "create:patients",
    "read:patients",
    "update:patients",
    "import:studies"
  ],
  "manager": [
    "read:users",
    "read:reports",
    "read:analytics",
    "read:sla_metrics"
  ],
  "viewer": [
    "read:studies",
    "read:reports",
    "read:patients"
  ]
}
```

### ABAC (Attribute-Based Access Control)

**Atributos:**

- `tenant_id` — Tenant do usuário
- `organization_id` — Organização do usuário
- `department_id` — Departamento do usuário
- `specialties` — Especialidades do radiologista
- `status` — Status do usuário (active, inactive, suspended)

**Exemplo de Política ABAC:**

```
Radiologista pode assinar laudo SE:
- role == "radiologist" AND
- status == "active" AND
- mfa_enabled == true AND
- crm_valid == true AND
- report.radiologist_id == user.id
```

### Isolamento Multi-Tenant

**Princípio:** Usuário só pode acessar dados do seu tenant

**Implementação:**

```
SELECT * FROM studies 
WHERE tenant_id = current_user.tenant_id
```

**Validação em Cada Requisição:**

```
if (study.tenant_id != current_user.tenant_id) {
  throw new ForbiddenException("Access denied");
}
```

---

## Criptografia

### Encryption at Rest

**Algoritmo:** AES-256-GCM

**Dados Criptografados:**

- Senhas (bcrypt)
- API Keys
- Certificados privados
- Dados sensíveis de pacientes

**Exemplo:**

```python
from cryptography.fernet import Fernet

key = Fernet.generate_key()
cipher = Fernet(key)
encrypted = cipher.encrypt(b"sensitive_data")
```

### Encryption in Transit

**Protocolo:** TLS 1.3+

**Certificado:** Let's Encrypt (auto-renovado)

**Cipher Suites:**

- TLS_AES_256_GCM_SHA384
- TLS_CHACHA20_POLY1305_SHA256
- TLS_AES_128_GCM_SHA256

**HSTS:** Habilitado (max-age=31536000)

### PKI (Public Key Infrastructure)

**Certificados para Assinatura Digital:**

**Tipos:**

- **A1:** Certificado de software (arquivo protegido por senha)
- **A3:** Certificado de hardware (token/smartcard)

**Emissores Aceitos:**

- Autoridades Certificadoras brasileiras (ICP-Brasil)
- DigiCert
- Comodo

**Validação:**

```
1. Extrair certificado do documento assinado
2. Validar cadeia de certificados
3. Validar data de validade
4. Validar revogação (CRL/OCSP)
5. Validar assinatura
```

### Key Rotation

**Política:**

- Chaves de criptografia: Rotação anual
- JWT Secret: Rotação semestral
- Certificados: Rotação antes de expirar (30 dias antes)

**Processo:**

```
1. Gerar nova chave
2. Manter chave antiga por período de transição
3. Usar nova chave para operações novas
4. Re-criptografar dados com chave antiga
5. Descartar chave antiga
```

---

## Conformidade

### LGPD (Lei Geral de Proteção de Dados)

**Princípios:**

- **Transparência:** Usuário sabe o que é coletado
- **Finalidade:** Dados usados apenas para finalidade declarada
- **Necessidade:** Coletar apenas dados necessários
- **Consentimento:** Usuário consente com coleta
- **Segurança:** Dados protegidos
- **Retenção:** Dados deletados após finalidade

**Implementação:**

- Política de Privacidade clara
- Consentimento explícito para coleta
- Direito de acesso aos dados
- Direito de correção
- Direito de deleção ("direito ao esquecimento")
- Direito de portabilidade
- Notificação de vazamento em 72 horas

### HIPAA (Health Insurance Portability and Accountability Act)

**Requisitos:**

- **Confidentiality:** Dados protegidos
- **Integrity:** Dados não alterados
- **Availability:** Dados acessíveis quando necessário

**Implementação:**

- Criptografia de dados sensíveis
- Controle de acesso baseado em roles
- Auditoria completa
- Backup e disaster recovery
- Segurança física (data centers)
- Segurança de rede (firewalls, VPN)

### Conformidade Regulatória

**Checklist:**

- [ ] Criptografia de dados em trânsito (TLS 1.3+)
- [ ] Criptografia de dados em repouso (AES-256)
- [ ] Autenticação multi-fator
- [ ] Controle de acesso baseado em roles
- [ ] Auditoria de todas as operações
- [ ] Backup automático
- [ ] Disaster recovery
- [ ] Segurança física
- [ ] Segurança de rede
- [ ] Política de privacidade
- [ ] Consentimento do usuário
- [ ] Direito de acesso/deleção

---

## Auditoria

### Audit Logging

**Cada operação registra:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440100",
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "550e8400-e29b-41d4-a716-446655440070",
  "action": "sign",
  "entity_type": "Report",
  "entity_id": "550e8400-e29b-41d4-a716-446655440060",
  "old_values": { "status": "in_review" },
  "new_values": { "status": "signed" },
  "ip_address": "192.168.1.100",
  "user_agent": "Mozilla/5.0...",
  "timestamp": "2026-07-17T15:30:00Z",
  "status": "success"
}
```

**Retenção:** Mínimo 7 anos

**Imutabilidade:** Não pode ser alterado após criação

### HMAC (Hash-Based Message Authentication Code)

**Objetivo:** Verificar integridade e autenticidade de mensagens

**Algoritmo:** HMAC-SHA256

**Exemplo:**

```python
import hmac
import hashlib

message = b"study_data"
secret = b"shared_secret"
signature = hmac.new(secret, message, hashlib.sha256).hexdigest()
```

**Uso:**

- Webhooks: Assinar payload com HMAC
- APIs: Assinar requisições com HMAC
- Eventos: Assinar eventos com HMAC

---

## Próximos Passos

### Imediato

- [ ] Implementar autenticação JWT
- [ ] Implementar MFA
- [ ] Implementar RBAC/ABAC

### Curto Prazo

- [ ] Implementar criptografia
- [ ] Implementar auditoria
- [ ] Implementar conformidade

### Médio Prazo

- [ ] Auditoria de segurança
- [ ] Penetration testing
- [ ] Certificação de conformidade

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [ADR-005](../adr/ADR-005-audit-traceability.md) | [001_CANONICAL_DATA_MODEL.md](./001_CANONICAL_DATA_MODEL.md)

> **Relacionado:** [003_API_CONTRACT.md](./003_API_CONTRACT.md) | [006_INTEGRATION_SPECIFICATION.md](./006_INTEGRATION_SPECIFICATION.md)
