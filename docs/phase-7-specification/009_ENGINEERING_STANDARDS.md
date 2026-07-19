# 009 - PADRÕES DE ENGENHARIA

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção  
**Classificação:** Especificação de Implementação

---

## 📋 Índice

1. [Objetivo](#objetivo)
2. [Escopo](#escopo)
3. [DDD (Domain-Driven Design)](#ddd-domain-driven-design)
4. [CQRS (Command Query Responsibility Segregation)](#cqrs-command-query-responsibility-segregation)
5. [Padrões de Camadas](#padrões-de-camadas)
6. [Padrões de Nomes](#padrões-de-nomes)
7. [Padrões de Erros](#padrões-de-erros)
8. [Padrões de Logs](#padrões-de-logs)
9. [Padrões de Testes](#padrões-de-testes)
10. [Próximos Passos](#próximos-passos)

---

## Objetivo

Definir os padrões de engenharia que guiam o desenvolvimento de todos os módulos da plataforma VOXEL HUB, garantindo qualidade, consistência, manutenibilidade e escalabilidade.

---

## Escopo

Este documento especifica:

- DDD (Domain-Driven Design)
- CQRS (Command Query Responsibility Segregation)
- Padrões de camadas (Controller, Service, Repository, DTO)
- Padrões de nomes
- Padrões de erros
- Padrões de logs
- Padrões de testes

---

## DDD (Domain-Driven Design)

### Conceitos Principais

#### 1. Ubiquitous Language

Linguagem comum entre desenvolvedores e stakeholders:

- `Study` — Estudo/Exame
- `Series` — Série de imagens
- `Instance` — Instância DICOM
- `Report` — Laudo
- `Radiologist` — Radiologista
- `Worklist` — Lista de trabalho

#### 2. Bounded Contexts

Domínios isolados com responsabilidades claras:

```
┌─────────────────────────────────────────┐
│         VOXEL HUB (Orquestrador)        │
├─────────────────────────────────────────┤
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│ │  PACS    │ │ Laudo   │ │   IA     │ │
│ │ Context  │ │ Context │ │ Context  │ │
│ └──────────┘ └──────────┘ └──────────┘ │
└─────────────────────────────────────────┘
```

#### 3. Agregados

Grupos de entidades com raiz agregada:

```
Study (Raiz Agregada)
├── Series
│   ├── Instance
│   └── Instance
├── Report
└── Metadata
```

#### 4. Repositórios

Interface para persistência:

```java
interface StudyRepository {
  Study findById(StudyId id);
  void save(Study study);
  void delete(StudyId id);
  List<Study> findByPatient(PatientId patientId);
}
```

---

## CQRS (Command Query Responsibility Segregation)

### Separação de Leitura e Escrita

```
┌─────────────────────────────────────────┐
│          VOXEL HUB                      │
├─────────────────────────────────────────┤
│                                         │
│  Commands (Escrita)  │  Queries (Leitura)
│  ─────────────────   │  ──────────────
│  CreateStudy         │  GetStudy
│  UpdateReport        │  ListStudies
│  SignReport          │  GetReportMetrics
│  AssignStudy         │  SearchStudies
│                      │
└─────────────────────────────────────────┘
```

### Commands

```java
// Command
class CreateStudyCommand {
  String patientId;
  String organizationId;
  String modality;
  String description;
}

// Command Handler
class CreateStudyCommandHandler {
  void handle(CreateStudyCommand cmd) {
    Study study = Study.create(cmd.patientId, cmd.organizationId, cmd.modality);
    repository.save(study);
    eventBus.publish(new StudyCreatedEvent(study.id));
  }
}
```

### Queries

```java
// Query
class GetStudyQuery {
  String studyId;
}

// Query Handler
class GetStudyQueryHandler {
  StudyDTO handle(GetStudyQuery query) {
    Study study = repository.findById(query.studyId);
    return StudyMapper.toDTO(study);
  }
}
```

---

## Padrões de Camadas

### Arquitetura em Camadas

```
┌─────────────────────────────────────────┐
│       Controller / API Layer            │ ← HTTP Requests
├─────────────────────────────────────────┤
│       Service Layer                     │ ← Business Logic
├─────────────────────────────────────────┤
│       Repository Layer                  │ ← Data Access
├─────────────────────────────────────────┤
│       Database / External Services      │ ← Persistence
└─────────────────────────────────────────┘
```

### Controller

```java
@RestController
@RequestMapping("/api/v1/studies")
class StudyController {
  
  @PostMapping
  @Authenticated
  @Authorized("create:studies")
  ResponseEntity<StudyDTO> createStudy(
    @RequestBody CreateStudyRequest request,
    @CurrentUser User user
  ) {
    CreateStudyCommand cmd = new CreateStudyCommand(
      request.patientId,
      request.organizationId,
      request.modality
    );
    
    Study study = commandBus.execute(cmd);
    return ResponseEntity.created(study.id).body(StudyMapper.toDTO(study));
  }
  
  @GetMapping("/{id}")
  @Authenticated
  ResponseEntity<StudyDTO> getStudy(
    @PathVariable String id,
    @CurrentUser User user
  ) {
    GetStudyQuery query = new GetStudyQuery(id);
    StudyDTO study = queryBus.execute(query);
    return ResponseEntity.ok(study);
  }
}
```

### Service

```java
@Service
class StudyService {
  
  private StudyRepository repository;
  private EventBus eventBus;
  
  public Study createStudy(String patientId, String organizationId, String modality) {
    // Validação
    if (!patientExists(patientId)) {
      throw new PatientNotFoundException(patientId);
    }
    
    // Criar agregado
    Study study = Study.create(patientId, organizationId, modality);
    
    // Persistir
    repository.save(study);
    
    // Publicar evento
    eventBus.publish(new StudyCreatedEvent(study.getId()));
    
    return study;
  }
  
  public void assignStudy(String studyId, String radiologistId) {
    Study study = repository.findById(studyId);
    study.assign(radiologistId);
    repository.save(study);
    eventBus.publish(new StudyAssignedEvent(study.getId(), radiologistId));
  }
}
```

### Repository

```java
@Repository
class StudyRepositoryImpl implements StudyRepository {
  
  private StudyJpaRepository jpaRepository;
  
  @Override
  public Study findById(StudyId id) {
    StudyEntity entity = jpaRepository.findById(id.getValue())
      .orElseThrow(() -> new StudyNotFoundException(id));
    return StudyMapper.toDomain(entity);
  }
  
  @Override
  public void save(Study study) {
    StudyEntity entity = StudyMapper.toEntity(study);
    jpaRepository.save(entity);
  }
  
  @Override
  public List<Study> findByPatient(PatientId patientId) {
    List<StudyEntity> entities = jpaRepository.findByPatientId(patientId.getValue());
    return entities.stream()
      .map(StudyMapper::toDomain)
      .collect(Collectors.toList());
  }
}
```

### DTO (Data Transfer Object)

```java
class StudyDTO {
  String id;
  String patientId;
  String organizationId;
  String modality;
  String status;
  LocalDateTime createdAt;
  String createdBy;
  
  // Getters
  public String getId() { return id; }
  public String getPatientId() { return patientId; }
  // ...
}
```

### Mapper

```java
class StudyMapper {
  
  public static Study toDomain(StudyEntity entity) {
    return Study.create(
      entity.getPatientId(),
      entity.getOrganizationId(),
      entity.getModality()
    );
  }
  
  public static StudyDTO toDTO(Study study) {
    StudyDTO dto = new StudyDTO();
    dto.id = study.getId().getValue();
    dto.patientId = study.getPatientId().getValue();
    dto.organizationId = study.getOrganizationId().getValue();
    dto.modality = study.getModality();
    dto.status = study.getStatus().toString();
    dto.createdAt = study.getCreatedAt();
    dto.createdBy = study.getCreatedBy();
    return dto;
  }
  
  public static StudyEntity toEntity(Study study) {
    StudyEntity entity = new StudyEntity();
    entity.setId(study.getId().getValue());
    entity.setPatientId(study.getPatientId().getValue());
    entity.setOrganizationId(study.getOrganizationId().getValue());
    entity.setModality(study.getModality());
    entity.setStatus(study.getStatus().toString());
    entity.setCreatedAt(study.getCreatedAt());
    entity.setCreatedBy(study.getCreatedBy());
    return entity;
  }
}
```

---

## Padrões de Nomes

### Convenções

| Elemento | Padrão | Exemplo |
|----------|--------|---------|
| Classe | PascalCase | `StudyService`, `PatientRepository` |
| Método | camelCase | `createStudy`, `findByPatient` |
| Variável | camelCase | `studyId`, `patientName` |
| Constante | UPPER_SNAKE_CASE | `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| Arquivo | PascalCase.java | `StudyService.java` |
| Pacote | lowercase.lowercase | `com.voxel.study.service` |

### Padrões de Nomes de Métodos

| Operação | Padrão | Exemplo |
|----------|--------|---------|
| Obter | `get`, `find`, `fetch` | `getStudy`, `findByPatient` |
| Criar | `create`, `make` | `createStudy` |
| Atualizar | `update`, `set` | `updateStudy` |
| Deletar | `delete`, `remove` | `deleteStudy` |
| Verificar | `is`, `has`, `can` | `isActive`, `hasPermission` |
| Contar | `count` | `countStudies` |
| Listar | `list`, `find` | `listStudies`, `findAll` |

---

## Padrões de Erros

### Hierarquia de Exceções

```
Exception
├── VoxelException (base)
│   ├── DomainException
│   │   ├── PatientNotFoundException
│   │   ├── StudyNotFoundException
│   │   └── InvalidStudyStateException
│   ├── ApplicationException
│   │   ├── ConcurrencyException
│   │   └── ValidationException
│   └── InfrastructureException
│       ├── DatabaseException
│       └── ExternalServiceException
```

### Exemplo de Exceção

```java
public class StudyNotFoundException extends DomainException {
  public StudyNotFoundException(StudyId id) {
    super(
      "STUDY_NOT_FOUND",
      String.format("Study with id %s not found", id.getValue()),
      404
    );
  }
}
```

### Tratamento de Erros

```java
@ExceptionHandler(StudyNotFoundException.class)
ResponseEntity<ErrorResponse> handleStudyNotFound(StudyNotFoundException e) {
  ErrorResponse response = new ErrorResponse(
    e.getCode(),
    e.getMessage(),
    e.getHttpStatus()
  );
  return ResponseEntity.status(e.getHttpStatus()).body(response);
}
```

---

## Padrões de Logs

### Níveis de Log

| Nível | Uso | Exemplo |
|-------|-----|---------|
| DEBUG | Informações de debug | `DEBUG: User login attempt from 192.168.1.1` |
| INFO | Informações gerais | `INFO: Study created successfully` |
| WARN | Avisos | `WARN: Study processing took longer than expected` |
| ERROR | Erros | `ERROR: Failed to process study: database connection lost` |

### Exemplo de Logging

```java
@Service
class StudyService {
  private static final Logger logger = LoggerFactory.getLogger(StudyService.class);
  
  public Study createStudy(String patientId, String organizationId, String modality) {
    logger.debug("Creating study for patient: {}", patientId);
    
    try {
      Study study = Study.create(patientId, organizationId, modality);
      repository.save(study);
      
      logger.info("Study created successfully: {}", study.getId());
      eventBus.publish(new StudyCreatedEvent(study.getId()));
      
      return study;
    } catch (Exception e) {
      logger.error("Failed to create study for patient: {}", patientId, e);
      throw new ApplicationException("Failed to create study", e);
    }
  }
}
```

---

## Padrões de Testes

### Pirâmide de Testes

```
        /\
       /  \
      / E2E \
     /______\
    /        \
   / Integration
  /____________\
 /              \
/    Unit Tests  \
/__________________\
```

### Testes Unitários

```java
@Test
void shouldCreateStudy() {
  // Arrange
  String patientId = "patient-123";
  String organizationId = "org-456";
  String modality = "CT";
  
  // Act
  Study study = Study.create(patientId, organizationId, modality);
  
  // Assert
  assertEquals(patientId, study.getPatientId().getValue());
  assertEquals(organizationId, study.getOrganizationId().getValue());
  assertEquals(modality, study.getModality());
  assertEquals(StudyStatus.PENDING, study.getStatus());
}
```

### Testes de Integração

```java
@SpringBootTest
@Transactional
class StudyServiceIntegrationTest {
  
  @Autowired
  private StudyService service;
  
  @Autowired
  private StudyRepository repository;
  
  @Test
  void shouldCreateAndPersistStudy() {
    // Act
    Study study = service.createStudy("patient-123", "org-456", "CT");
    
    // Assert
    Study persisted = repository.findById(study.getId());
    assertNotNull(persisted);
    assertEquals(study.getId(), persisted.getId());
  }
}
```

---

## Próximos Passos

### Imediato

- [ ] Aplicar padrões a todos os módulos
- [ ] Code review baseado em padrões
- [ ] Documentar exceções do padrão

### Curto Prazo

- [ ] Implementar linting automático
- [ ] Implementar testes automáticos
- [ ] Implementar code coverage

### Médio Prazo

- [ ] Revisar padrões
- [ ] Adicionar novos padrões conforme necessário
- [ ] Treinar time

---

**Versão:** 1.0.0  
**Data:** 17 de julho de 2026  
**Autor:** Manus AI - Enterprise Software Architect  
**Status:** 🟡 Em Produção

---

> **Dependências:** [001_CANONICAL_DATA_MODEL.md](./001_CANONICAL_DATA_MODEL.md) | [008_DATABASE_CANONICAL_MODEL.md](./008_DATABASE_CANONICAL_MODEL.md)

> **Relacionado:** [010_ARCHITECTURE_VALIDATION.md](./010_ARCHITECTURE_VALIDATION.md)
