# 004 - ESPECIFICAÇÃO DE WORKFLOWS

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
4. [Workflow Padrão](#workflow-padrão)
5. [Workflow de Mamografia](#workflow-de-mamografia)
6. [Workflow de Tomografia](#workflow-de-tomografia)
7. [Workflow de Ressonância](#workflow-de-ressonância)
8. [Workflow de Ultrassom](#workflow-de-ultrassom)
9. [Workflow de Hemodinâmica](#workflow-de-hemodinâmica)
10. [Estados e Transições](#estados-e-transições)
11. [SLAs e Métricas](#slas-e-métricas)
12. [Próximos Passos](#próximos-passos)

---

## Objetivo

Definir os workflows clínicos completos da plataforma VOXEL HUB, especificando o fluxo de cada tipo de exame desde a aquisição até a entrega, incluindo estados, transições, atores, eventos, SLAs e tratamento de exceções.

---

## Escopo

Este documento especifica:

- Workflow padrão genérico
- 5+ workflows por modalidade (Mamografia, Tomografia, Ressonância, Ultrassom, Hemodinâmica)
- Estados e transições
- Atores envolvidos
- Eventos disparados
- SLAs
- Tratamento de exceções

---

## Contexto

Os workflows definem o fluxo clínico e operacional da plataforma. Cada modalidade tem características específicas que requerem workflows customizados.

**Princípio Fundamental:** Cada estudo segue um workflow bem definido, rastreável e auditável.

---

## Workflow Padrão

```
Paciente → RIS → PACS → IA → Radiologista → Assinatura → Portal → Entrega
```

### Fases

1. **Aquisição** — Equipamento adquire imagens
2. **Importação** — PACS importa imagens
3. **Pré-processamento** — IA faz pré-processamento
4. **Análise** — Radiologista analisa
5. **Relatório** — Radiologista escreve relatório
6. **Revisão** — Revisor revisa (opcional)
7. **Assinatura** — Radiologista assina
8. **Entrega** — Portal entrega ao paciente/médico

### Atores

- **Paciente** — Realiza o exame
- **Técnico** — Adquire as imagens
- **PACS** — Importa e armazena
- **IA** — Processa automaticamente
- **Radiologista** — Analisa e escreve relatório
- **Revisor** — Revisa (opcional)
- **Portal** — Entrega resultado

### Eventos Principais

- `study.created` — Estudo criado
- `study.imported` — Imagens importadas
- `ai_processing.started` — IA iniciada
- `ai_processing.completed` — IA concluída
- `study.assigned` — Atribuído a radiologista
- `study.started` — Radiologista iniciou
- `report.created` — Relatório criado
- `report.submitted_for_review` — Submetido para revisão
- `report.signed` — Assinado
- `report.delivered` — Entregue

---

## Workflow de Mamografia

**Modalidade:** Mamografia Digital (2D/3D)

**Duração Típica:** 2-4 horas

```mermaid
graph LR
    A["Aquisição<br/>Mamógrafo"] -->|estudo.criado| B["Importação<br/>PACS"]
    B -->|estudo.importado| C["IA: Detecção<br/>de Nódulos"]
    C -->|ia.concluída| D["Roteamento<br/>Automático"]
    D -->|estudo.atribuído| E["Radiologista<br/>Analisa"]
    E -->|relatório.criado| F["Revisão<br/>Opcional"]
    F -->|revisão.concluída| G["Assinatura<br/>Digital"]
    G -->|relatório.assinado| H["Portal<br/>Entrega"]
    
    style A fill:#90EE90
    style B fill:#FFD700
    style C fill:#87CEEB
    style D fill:#DDA0DD
    style E fill:#FFB6C1
    style F fill:#FFB6C1
    style G fill:#98FB98
    style H fill:#FFA07A
```

### Estados

| Estado | Descrição | Ator | Duração |
|--------|-----------|------|---------|
| `acquisition` | Mamógrafo adquirindo imagens | Técnico | 5-10 min |
| `importing` | PACS importando imagens | Sistema | 5-15 min |
| `ai_processing` | IA detectando nódulos | Sistema | 2-5 min |
| `routing` | Roteamento automático | Sistema | 1 min |
| `assigned` | Atribuído a radiologista | Sistema | 0 min |
| `analysis` | Radiologista analisando | Radiologista | 15-30 min |
| `reporting` | Radiologista escrevendo relatório | Radiologista | 10-20 min |
| `review` | Revisor revisando (opcional) | Revisor | 5-10 min |
| `signing` | Assinando digitalmente | Radiologista | 2 min |
| `delivery` | Entregando ao paciente/médico | Portal | 1 min |

### Regras de Negócio

- IA deve detectar nódulos com confiança > 0.8
- Mamografia com achados suspeitos → prioridade URGENT
- SLA: 4 horas para assinatura
- Revisão obrigatória se IA detectou achados
- Não pode ser assinado sem revisão se IA detectou achados

### Exceções

| Exceção | Tratamento |
|---------|-----------|
| Imagens de baixa qualidade | Técnico refaz aquisição |
| IA falha | Radiologista analisa manualmente |
| Radiologista não disponível | Roteamento para outro radiologista |
| Timeout na assinatura | Notificação e escalação |

---

## Workflow de Tomografia

**Modalidade:** Tomografia Computadorizada (CT)

**Duração Típica:** 1-3 horas

```mermaid
graph LR
    A["Aquisição<br/>Tomógrafo"] -->|estudo.criado| B["Importação<br/>PACS"]
    B -->|estudo.importado| C["Pré-processamento<br/>Reconstrução"]
    C -->|pré-proc.concluída| D["IA: Análise<br/>Automática"]
    D -->|ia.concluída| E["Roteamento<br/>Automático"]
    E -->|estudo.atribuído| F["Radiologista<br/>Analisa"]
    F -->|relatório.criado| G["Assinatura<br/>Digital"]
    G -->|relatório.assinado| H["Portal<br/>Entrega"]
    
    style A fill:#90EE90
    style B fill:#FFD700
    style C fill:#87CEEB
    style D fill:#87CEEB
    style E fill:#DDA0DD
    style F fill:#FFB6C1
    style G fill:#98FB98
    style H fill:#FFA07A
```

### Estados

| Estado | Descrição | Duração |
|--------|-----------|---------|
| `acquisition` | Tomógrafo adquirindo | 5-15 min |
| `importing` | PACS importando | 10-30 min |
| `reconstruction` | Reconstrução de imagens | 5-15 min |
| `ai_processing` | IA analisando | 3-10 min |
| `routing` | Roteamento automático | 1 min |
| `assigned` | Atribuído | 0 min |
| `analysis` | Radiologista analisando | 20-40 min |
| `reporting` | Escrevendo relatório | 10-20 min |
| `signing` | Assinando | 2 min |
| `delivery` | Entregando | 1 min |

### Regras de Negócio

- Reconstrução obrigatória antes de análise
- IA pode sugerir diagnóstico diferencial
- SLA: 3 horas para assinatura
- Tomografia com contraste requer validação de creatinina
- Achados críticos → notificação imediata ao médico

---

## Workflow de Ressonância

**Modalidade:** Ressonância Magnética (MR)

**Duração Típica:** 2-4 horas

```mermaid
graph LR
    A["Aquisição<br/>Ressonância"] -->|estudo.criado| B["Importação<br/>PACS"]
    B -->|estudo.importado| C["Pré-processamento<br/>Registro"]
    C -->|pré-proc.concluída| D["IA: Segmentação<br/>Automática"]
    D -->|ia.concluída| E["Roteamento<br/>Automático"]
    E -->|estudo.atribuído| F["Radiologista<br/>Analisa"]
    F -->|relatório.criado| G["Assinatura<br/>Digital"]
    G -->|relatório.assinado| H["Portal<br/>Entrega"]
    
    style A fill:#90EE90
    style B fill:#FFD700
    style C fill:#87CEEB
    style D fill:#87CEEB
    style E fill:#DDA0DD
    style F fill:#FFB6C1
    style G fill:#98FB98
    style H fill:#FFA07A
```

### Estados

| Estado | Descrição | Duração |
|--------|-----------|---------|
| `acquisition` | Ressonância adquirindo | 20-40 min |
| `importing` | PACS importando | 10-30 min |
| `registration` | Registro de imagens | 5-15 min |
| `ai_processing` | IA segmentando | 5-10 min |
| `routing` | Roteamento automático | 1 min |
| `assigned` | Atribuído | 0 min |
| `analysis` | Radiologista analisando | 20-40 min |
| `reporting` | Escrevendo relatório | 15-25 min |
| `signing` | Assinando | 2 min |
| `delivery` | Entregando | 1 min |

### Regras de Negócio

- Registro obrigatório para comparação com exames anteriores
- IA deve segmentar estruturas de interesse
- SLA: 4 horas para assinatura
- Ressonância com achados críticos → notificação imediata
- Comparação com exames anteriores obrigatória

---

## Workflow de Ultrassom

**Modalidade:** Ultrassom (US)

**Duração Típica:** 1-2 horas

```mermaid
graph LR
    A["Aquisição<br/>Ultrassonógrafo"] -->|estudo.criado| B["Importação<br/>PACS"]
    B -->|estudo.importado| C["IA: Análise<br/>Automática"]
    C -->|ia.concluída| D["Roteamento<br/>Automático"]
    D -->|estudo.atribuído| E["Ultrassonografista<br/>Analisa"]
    E -->|relatório.criado| F["Assinatura<br/>Digital"]
    F -->|relatório.assinado| G["Portal<br/>Entrega"]
    
    style A fill:#90EE90
    style B fill:#FFD700
    style C fill:#87CEEB
    style D fill:#DDA0DD
    style E fill:#FFB6C1
    style F fill:#98FB98
    style G fill:#FFA07A
```

### Estados

| Estado | Descrição | Duração |
|--------|-----------|---------|
| `acquisition` | Ultrassonógrafo adquirindo | 10-20 min |
| `importing` | PACS importando | 5-10 min |
| `ai_processing` | IA analisando | 2-5 min |
| `routing` | Roteamento automático | 1 min |
| `assigned` | Atribuído | 0 min |
| `analysis` | Ultrassonografista analisando | 10-20 min |
| `reporting` | Escrevendo relatório | 5-15 min |
| `signing` | Assinando | 2 min |
| `delivery` | Entregando | 1 min |

### Regras de Negócio

- Ultrassom requer presença do ultrassonografista durante aquisição
- IA pode sugerir medidas automáticas
- SLA: 2 horas para assinatura
- Achados críticos → notificação imediata
- Sem revisão obrigatória (operador é o radiologista)

---

## Workflow de Hemodinâmica

**Modalidade:** Hemodinâmica (HD)

**Duração Típica:** 2-5 horas

```mermaid
graph LR
    A["Procedimento<br/>Cateterismo"] -->|estudo.criado| B["Gravação<br/>Imagens"]
    B -->|gravação.concluída| C["Importação<br/>PACS"]
    C -->|estudo.importado| D["Pré-processamento<br/>Sincronização"]
    D -->|pré-proc.concluída| E["IA: Análise<br/>Funcional"]
    E -->|ia.concluída| F["Roteamento<br/>Cardiologista"]
    F -->|estudo.atribuído| G["Cardiologista<br/>Analisa"]
    G -->|relatório.criado| H["Assinatura<br/>Digital"]
    H -->|relatório.assinado| I["Portal<br/>Entrega"]
    
    style A fill:#90EE90
    style B fill:#FFD700
    style C fill:#FFD700
    style D fill:#87CEEB
    style E fill:#87CEEB
    style F fill:#DDA0DD
    style G fill:#FFB6C1
    style H fill:#98FB98
    style I fill:#FFA07A
```

### Estados

| Estado | Descrição | Duração |
|--------|-----------|---------|
| `procedure` | Cateterismo em andamento | 30-60 min |
| `recording` | Gravando imagens | 30-60 min |
| `importing` | PACS importando | 10-20 min |
| `synchronization` | Sincronizando com ECG | 5-10 min |
| `ai_processing` | IA analisando função | 5-15 min |
| `routing` | Roteamento para cardiologista | 1 min |
| `assigned` | Atribuído | 0 min |
| `analysis` | Cardiologista analisando | 20-40 min |
| `reporting` | Escrevendo relatório | 15-30 min |
| `signing` | Assinando | 2 min |
| `delivery` | Entregando | 1 min |

### Regras de Negócio

- Hemodinâmica requer presença de cardiologista durante procedimento
- Sincronização com ECG obrigatória
- IA analisa função ventricular e fluxo
- SLA: 4 horas para assinatura
- Achados críticos → notificação imediata ao médico responsável
- Relatório deve incluir medidas funcionais

---

## Estados e Transições

### Máquina de Estados Global

```mermaid
stateDiagram-v2
    [*] --> pending: study.created
    pending --> acquiring: acquisition.started
    acquiring --> importing: acquisition.completed
    importing --> preprocessing: import.completed
    preprocessing --> ai_processing: preprocessing.completed
    ai_processing --> routing: ai.completed
    routing --> assigned: routing.completed
    assigned --> analysis: study.assigned
    analysis --> reporting: analysis.completed
    reporting --> review: report.created
    review --> signing: review.completed
    signing --> delivery: report.signed
    delivery --> [*]: report.delivered
    
    analysis --> analysis: analysis.continued
    reporting --> reporting: report.updated
    review --> reporting: review.rejected
    
    acquiring --> error: acquisition.failed
    importing --> error: import.failed
    ai_processing --> error: ai.failed
    error --> [*]: error.resolved
```

### Transições Válidas

| De | Para | Evento | Condição |
|----|------|--------|----------|
| `pending` | `acquiring` | `acquisition.started` | Técnico iniciou |
| `acquiring` | `importing` | `acquisition.completed` | Imagens adquiridas |
| `importing` | `preprocessing` | `import.completed` | Imagens importadas |
| `preprocessing` | `ai_processing` | `preprocessing.completed` | Pré-processamento OK |
| `ai_processing` | `routing` | `ai.completed` | IA concluída |
| `routing` | `assigned` | `routing.completed` | Radiologista atribuído |
| `assigned` | `analysis` | `study.assigned` | Radiologista aceitou |
| `analysis` | `reporting` | `analysis.completed` | Análise concluída |
| `reporting` | `review` | `report.created` | Relatório criado |
| `review` | `signing` | `review.completed` | Revisão aprovada |
| `review` | `reporting` | `review.rejected` | Revisão rejeitada |
| `signing` | `delivery` | `report.signed` | Assinado digitalmente |
| `delivery` | `[*]` | `report.delivered` | Entregue |

---

## SLAs e Métricas

### SLAs por Modalidade

| Modalidade | SLA | Prioridade |
|-----------|-----|-----------|
| Mamografia | 4 horas | Routine |
| Tomografia | 3 horas | Routine |
| Ressonância | 4 horas | Routine |
| Ultrassom | 2 horas | Routine |
| Hemodinâmica | 4 horas | Routine |

### SLAs por Prioridade

| Prioridade | SLA | Notificação |
|-----------|-----|------------|
| STAT | 30 minutos | Imediata |
| URGENT | 1 hora | Imediata |
| ROUTINE | Conforme modalidade | Ao completar |

### Métricas de Monitoramento

- **TAT (Turn Around Time):** Tempo total do workflow
- **Utilização:** % de tempo em cada estado
- **Throughput:** Estudos/hora
- **SLA Compliance:** % de estudos dentro do SLA
- **Error Rate:** % de estudos com erro

---

## Próximos Passos

### Imediato

- [ ] Validar workflows com stakeholders clínicos
- [ ] Definir SLAs finais
- [ ] Implementar máquina de estados

### Curto Prazo

- [ ] Implementar workflows
- [ ] Implementar monitoramento de SLA
- [ ] Implementar alertas

### Médio Prazo

- [ ] Adicionar novos workflows conforme necessário
- [ ] Otimizar workflows baseado em métricas
- [ ] Implementar workflows customizáveis

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [001_CANONICAL_DATA_MODEL.md](./001_CANONICAL_DATA_MODEL.md) | [002_EVENT_CATALOG.md](./002_EVENT_CATALOG.md)

> **Relacionado:** [004_WORKFLOW_SPECIFICATION.md](./004_WORKFLOW_SPECIFICATION.md) | [010_ARCHITECTURE_VALIDATION.md](./010_ARCHITECTURE_VALIDATION.md)
