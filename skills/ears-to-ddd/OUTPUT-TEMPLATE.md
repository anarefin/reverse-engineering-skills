# Output Template — DDD/CQRS/ES EARS Specification

Use this template to generate the output file. Replace all `{placeholders}`.
Every section heading and REQ numbering pattern must be followed exactly.
Requirements are numbered `DDD-REQ-NNN` sequentially across all sections.

---

## File Header

```markdown
# {Domain Name} — DDD/CQRS/Event-Sourcing Business Requirements Specification (EARS)

> **Format:** Easy Approach to Requirements Syntax (EARS) — DDD/CQRS/ES Edition
> **Source:** Converted from layered-architecture EARS spec `{original-file-name}`
> **Architecture:** bits.ddd command-side service (Spring Boot {version}, Java {version})
> **Aggregate:** `{AggregateName}` — MongoDB document, `{collection_name}` collection
> **Traceability:** Every DDD-REQ cites the original REQ-NNN(s) it was derived from.

---

## Document Conventions

| Marker | Meaning |
|--------|---------|
| `[INFERRED]` | Required by bits.ddd pattern; no explicit requirement in source EARS |
| `[SOURCE: REQ-NNN]` | Derived from original requirement REQ-NNN |
| `[CONSOLIDATED: REQ-NNN, REQ-MMM]` | Derived from multiple original requirements |
| `[UNCHANGED]` | Copied verbatim from the original EARS (cross-cutting concern) |
| `[PSEUDOCODE]` | Java-adjacent pseudocode block — describes behaviour without full implementation syntax |
```

---

## Section 1 — Cross-Cutting Requirements

Copy each cross-cutting requirement from the original EARS verbatim.
Renumber as `DDD-REQ-001`, `DDD-REQ-002`, etc. Add `[UNCHANGED]` and source
citation.

```markdown
## Cross-Cutting Requirements

### DDD-REQ-001 — {Title from original REQ}

{Original requirement text, copied verbatim.}

> 📎 Source: REQ-NNN [UNCHANGED]

---

### DDD-REQ-002 — {Title from original REQ}
...
```

---

## Section 2 — Domain Layer

### 2a — Aggregate Root

```markdown
## Domain Layer

### DDD-REQ-NNN — Aggregate Root: {AggregateName}

The {Domain} system shall implement `{AggregateName}` as the aggregate root,
extending `AggregateRoot<String>` from `com.bits.ddd.domain.aggregate`. The
aggregate shall be annotated with `@Document(collection = "{collection_name}")`.
Its identity shall be a UUID string generated at creation time.

The aggregate shall own the following fields:
- `{fieldName}` — `{type}` — {description}
- ... (one bullet per aggregate field)

**Behaviour — create(creationData):** [PSEUDOCODE]

```pseudocode
create(creationData):
  id = UUID.generate()
  // populate all aggregate fields from creationData

  context = new {AggregateName}ValidationContext(creationData.member, creationData.loanProduct, ...)
  errors = validateInvariants(context)
  IF errors is not empty THEN
    failureEvent = {AggregateName}FailedEvent.validationError(creationData.traceId, errors)
    THROW LoanProposalSourceDataValidationException(failureEvent)
  END IF

  this.status = DomainStatus.CREATED
  addEvent({AggregateName}EventMapper.toCreatedEvent(this))
  RETURN this
```

**Behaviour — update(updateData):** [PSEUDOCODE]

```pseudocode
update(updateData):
  context = new {AggregateName}ValidationContext(updateData.member, updateData.loanProduct, ...)
  errors = validateInvariants(context)
  IF errors is not empty THEN
    failureEvent = {AggregateName}FailedEvent.validationError(updateData.traceId, errors)
    THROW LoanProposalSourceDataValidationException(failureEvent)
  END IF

  // merge non-null fields from updateData into existing aggregate fields
  this.{valueObject} = this.{valueObject}.partialUpdate(updateData.{fields})
  this.{simpleField} = updateData.{field} != null ? updateData.{field} : this.{simpleField}
  this.status = DomainStatus.UPDATED
  this.modificationAudit = new ModificationAudit(updateData.updatedBy, now())
  addEvent({AggregateName}EventMapper.toUpdatedEvent(this))
```

**Behaviour — approve(approvalData):** [PSEUDOCODE]

```pseudocode
approve(approvalData):
  IF this.status != CREATED AND this.status != UPDATED THEN  // HANDLER_GUARD
    THROW validationError(approvalData.traceId, APPROVAL_FAILED, approvalData.id)
  END IF
  IF approvalData.approvedLoanAmount > this.{valueObject}.proposedLoanAmount THEN  // HANDLER_GUARD
    THROW validationError(approvalData.traceId, APPROVAL_AMOUNT_EXCEEDED, approvalData.id)
  END IF

  this.approvalInfo = new ApprovalInfo(approvalData.approvedLoanAmount,
                                       approvalData.approvedGrantAmount,
                                       approvalData.approvedDurationInMonths,
                                       now(), approvalData.approvedBy, approvalData.approverId)
  this.status = DomainStatus.APPROVED
  this.modificationAudit = new ModificationAudit(approvalData.approvedBy, now())
  addEvent({AggregateName}EventMapper.toApprovedEvent(this))
```

**Behaviour — reject(rejectionData):** [PSEUDOCODE]

```pseudocode
reject(rejectionData):
  IF this.status != CREATED AND this.status != UPDATED THEN  // HANDLER_GUARD
    THROW validationError(rejectionData.traceId, REJECTION_FAILED, rejectionData.id)
  END IF

  this.proposalRemarks = rejectionData.reason
  this.status = DomainStatus.REJECTED
  this.modificationAudit = new ModificationAudit(rejectionData.rejectedBy, now())
  addEvent({AggregateName}EventMapper.toRejectedEvent(this))
```

{For domain-specific state transitions, e.g. disburse — follow the same guard-then-mutate-then-emit pattern:}

```pseudocode
{disburse}({actionData}):
  IF this.status != APPROVED THEN  // HANDLER_GUARD
    THROW validationError({actionData}.traceId, {ACTION}_FAILED, {actionData}.id)
  END IF

  // mutate relevant fields
  this.status = {DOMAIN_SPECIFIC_STATUS}  // e.g. DISBURSED from local enum
  this.modificationAudit = new ModificationAudit({actionData}.{actorField}, now())
  addEvent({AggregateName}EventMapper.to{PastTense}Event(this))
```

> 📎 Source: {REQ-NNN} [SOURCE: REQ-NNN]

---

### DDD-REQ-NNN — Value Object: {ValueObjectName}

The {Domain} system shall model `{ValueObjectName}` as an immutable Java
`record` in `domain/value/`. It shall contain the following components:
- `{fieldName}` — `{type}`
- ...

Where a `LocalDateTime` field is present, it shall be annotated with
`@JsonFormat(shape = JsonFormat.Shape.STRING)`.

{If the value object supports partial update (like ProposalInfo):}
The record shall expose a `partialUpdate(...)` method that returns a new
instance merging non-null incoming values with existing values.

> 📎 Source: {REQ-NNN}

---

### DDD-REQ-NNN — Value Object: {AnotherValueObjectName}

...same pattern...

---
```

### 2b — Status Lifecycle

```markdown
### DDD-REQ-NNN — Status Lifecycle: {AggregateName}

The {AggregateName} aggregate shall track its lifecycle through the following
states using `DomainStatus` from `com.bits.ddd.shared.domain.enums`:

| State | Trigger | Previous States |
|-------|---------|-----------------|
| `CREATED` | `{AggregateName}.create(...)` | — (initial) |
| `UPDATED` | `{AggregateName}.update(...)` | CREATED, UPDATED |
| `APPROVED` | `{AggregateName}.approve(...)` | CREATED, UPDATED |
| `REJECTED` | `{AggregateName}.reject(...)` | CREATED, UPDATED |
{| `DISBURSED` | `{AggregateName}.disburse(...)` | APPROVED |}

{If any domain-specific states exist:}
The system shall also define a local `{AggregateName}Status` enum in
`domain/enums/` for domain-specific states not covered by `DomainStatus`:
- `{DOMAIN_SPECIFIC_STATE}` — {description}

> 📎 Source: {REQ-NNN, REQ-NNN}

---
```

### 2c — Validation Context

```markdown
### DDD-REQ-NNN — Validation Context: {AggregateName}ValidationContext

The {Domain} system shall define a `{AggregateName}ValidationContext` record
in `domain/specification/context/` implementing the following context interfaces:
- `{ContextInterface1}` — requires `{field}: {Type}`
- `{ContextInterface2}` — requires `{field}: {Type}`, `{field}: {Type}`

The context shall be instantiated by the aggregate before running domain
specifications on every `create(...)` and `update(...)` call.

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

### 2d — Domain Specifications (one per `DOMAIN_SPECIFICATION` from Phase 6)

```markdown
### DDD-REQ-NNN — Specification: {RuleName}Specification

The {Domain} system shall implement `{RuleName}Specification` in
`domain/specification/rules/`, implementing `Specification<ValidationContext>`.

**Rule:** {Original validation rule text from EARS}

When the rule is violated, the specification shall add a `LocalizedMessage`
to the error map using key `{MessageKey.ERROR_KEY.getKey()}` with dynamic
arguments `{[args]}`.

**Behaviour — validate(context):** [PSEUDOCODE]

```pseudocode
validate(context):
  errors = new HashMap
  entityContext = ({ContextInterface}) context

  IF entityContext.{entity}() is null THEN
    RETURN errors  // null-safe early exit — missing source data is handled upstream
  END IF

  IF {ruleCondition derived from EARS requirement text} THEN
    // e.g. member.personal.nationalId == null
    // e.g. member.age > loanProduct.maxAgeLimit
    // e.g. loanProduct.isActive == false OR loanProduct.expiryDate < businessDate
    errors.put(MessageKey.{ENTITY}.getKey(),
               LocalizedMessage(key   = MessageKey.{RULE_FAILED}.getKey(),
                                args  = [entityContext.{entity}().getId()]))
  END IF
  RETURN errors
```

> 📎 Source: {REQ-NNN}

---

### DDD-REQ-NNN — Specification Composition

The {AggregateName} aggregate shall compose domain specifications in the
following order for all `create` and `update` operations:

```
new {Spec1}Specification<>()
    .and(new {Spec2}Specification<>())
    .and(new {Spec3}Specification<>())
```

If the composed specification returns any errors, the aggregate shall wrap them
in `{AggregateName}FailedEvent.validationError(traceId, errors)` and throw
`LoanProposalSourceDataValidationException`.

> 📎 Source: {REQ-NNN, REQ-NNN} [INFERRED]

---
```

### 2e — Domain Events

```markdown
### DDD-REQ-NNN — Domain Events: {AggregateName}

The {AggregateName} aggregate shall emit the following domain events via
`addEvent(...)` at the end of each successful state transition:

| State Transition | Domain Event Class |
|-----------------|-------------------|
| create → CREATED | `{AggregateName}CreatedEvent` |
| update → UPDATED | `{AggregateName}UpdatedEvent` |
| approve → APPROVED | `{AggregateName}ApprovedEvent` |
| reject → REJECTED | `{AggregateName}RejectedEvent` |
{| disburse → DISBURSED | `{AggregateName}DisbursedEvent` |}

All event classes are sourced from `com.bits.ddd.contracts.{domain}.event.*`
and shall NOT be defined locally. Event mapping shall be delegated to
`{AggregateName}EventMapper` in `domain/mapper/`.

> 📎 Source: {REQ-NNN} [INFERRED]

---

### DDD-REQ-NNN — Failure Event: {AggregateName}FailedEvent

When any domain invariant or state-guard check fails, the {AggregateName}
aggregate shall construct a `{AggregateName}FailedEvent` from
`com.bits.ddd.contracts.{domain}.event.*` and throw it wrapped inside
`LoanProposalSourceDataValidationException` from
`com.bits.ddd.presentation.exception.domain`.

Two failure factory methods shall be used:
- `{AggregateName}FailedEvent.validationError(traceId, errors)` — for domain
  invariant failures
- `{AggregateName}FailedEvent.sourceDataError(traceId, errorCode, errors)` —
  for source-data fetch failures

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

### 2f — Message Keys

```markdown
### DDD-REQ-NNN — i18n Message Keys: {AggregateName}MessageKey

The {Domain} system shall define a local `{AggregateName}MessageKey` enum in
the top-level `enums/` package. Each enum constant shall carry a `getKey()`
method returning the i18n key string used in `LocalizedMessage` instances.

Required keys:
- `{ENTITY_KEY}` — entity identifier key (e.g. `"loanProposal"`)
- `{APPROVAL_FAILED}` — status guard failure on approve
- `{REJECTION_FAILED}` — status guard failure on reject
- `{NOT_FOUND}` — aggregate not found by ID
- {any domain-specific validation keys identified in Phase 6}

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

---

## Section 3 — Application Layer

### 3a — Parameter Objects

```markdown
## Application Layer

### DDD-REQ-NNN — Parameter Object: {AggregateName}CreationData

The {Domain} system shall define `{AggregateName}CreationData` in
`domain/param/` as a data-transfer object carrying all data needed to
construct the aggregate. It shall include:
- All command fields mapped from `{AggregateName}CreateCommand`
- All source-data snapshots mapped from `{AggregateName}SourceData`
- `trace_id` — propagated from the command for failure event construction

> 📎 Source: {REQ-NNN} [INFERRED]

---

### DDD-REQ-NNN — Parameter Object: {AggregateName}UpdateData
### DDD-REQ-NNN — Parameter Object: {AggregateName}ApprovalData
### DDD-REQ-NNN — Parameter Object: {AggregateName}RejectionData

...same pattern for each command type...

---
```

### 3b — Source Data

```markdown
### DDD-REQ-NNN — Source Data DTO: {AggregateName}SourceData

The {Domain} system shall define `{AggregateName}SourceData` in
`application/dto/` holding optional snapshots for each `SOURCE_DATA` entity.
Fields shall be nullable; the source-data service populates only the entities
included in the request map.

Fields:
{- `{entityName}` — `{DomainModel}` — populated when EntityType `"{KEY}"` is requested}

> 📎 Source: {REQ-NNN, REQ-NNN} [INFERRED]

---

### DDD-REQ-NNN — Source Data Request Map: {AggregateName}SourceDataRequest

The {Domain} system shall define `{AggregateName}SourceDataRequest` in
`application/service/` with static factory methods:

**Create command map** — always includes:
{| `EntityType.{KEY}` | `command.get{FieldName}()` |}
{| `EntityType.COUNTRY` | `"BD"` (hardcoded) |}

**Update command map** — conditionally includes (non-null fields only):
{| `EntityType.{KEY}` | `command.get{FieldName}()` — only when non-null |}

> 📎 Source: {REQ-NNN} [INFERRED]

---

### DDD-REQ-NNN — Source Data Service: {AggregateName}SourceDataService

The {Domain} system shall implement `{AggregateName}SourceDataService`
implementing `SourceDataService<{AggregateName}SourceData>` in
`application/service/`. The service shall:

1. Read `trace_id` from `MDC.get("trace_id")`, falling back to `"no-trace-id"`.
2. Fan out fetch calls concurrently using `CompletableFuture` per entity in
   the request map.
3. Delegate each fetch to `{AggregateName}SourceDataFactory`.
4. On any fetch error, collect errors and throw
   `{AggregateName}FailedEvent.sourceDataError(...)` wrapped in
   `LoanProposalSourceDataValidationException`.
5. Be annotated with `@Observed` for Micrometer tracing.

**Behaviour — getSourceData(entityTypeIdMap):** [PSEUDOCODE]

```pseudocode
getSourceData(entityTypeIdMap):
  traceId = MDC.get("trace_id") ?? "no-trace-id"

  futures = []
  FOR EACH (entityType, id) IN entityTypeIdMap DO
    future = CompletableFuture.supplyAsync(() -> factory.fetch(entityType, id))
    futures.add(future)
  END FOR
  // Always fetch Country with hardcoded "BD" regardless of command content
  futures.add(CompletableFuture.supplyAsync(() -> factory.fetch("COUNTRY", "BD")))

  CompletableFuture.allOf(futures).join()  // wait for all

  errors = []
  FOR EACH future IN futures DO
    IF future failed THEN
      errors.add(future.cause.message)
    END IF
  END FOR

  IF errors is not empty THEN
    failureEvent = {AggregateName}FailedEvent.sourceDataError(traceId, SOURCE_DATA_ERROR, errors)
    THROW LoanProposalSourceDataValidationException(failureEvent)
  END IF

  RETURN assembleSourceData(futures.results)  // populate {AggregateName}SourceData fields
```

> 📎 Source: {REQ-NNN} [INFERRED]

---

### DDD-REQ-NNN — Source Data Factory: {AggregateName}SourceDataFactory

The {Domain} system shall implement `{AggregateName}SourceDataFactory` in
`application/service/`. In a `@PostConstruct` method it shall register a
snapshot creator per `EntityType` key, each delegating to its corresponding
infrastructure repository. Each snapshot creator converts the repository result
using `toModel()` + `JsonUtil.convert(...)`.

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

### 3c — Command Handlers (one per command)

```markdown
### DDD-REQ-NNN — Command Handler: {Verb}{AggregateName}CommandHandler

The {Domain} system shall implement `{Verb}{AggregateName}CommandHandler` in
`application/commandhandler/`, annotated `@RegisterCommandHandler @Service`,
implementing `CommandHandler<{Verb}{AggregateName}Command>`.

**Responsibilities (in order):**
{For create:}
1. Fetch source data: `sourceDataService.getSourceData(SourceDataRequest.getSourceCollectionIdMap(command))`
2. Map to param object: `{AggregateName}DataMapper.toCreationData(command, sourceData)`
3. Create aggregate: `{AggregateName}.create(creationData)`
4. Persist: `persistenceService.persist(aggregate)`
5. Publish events: `messagingProcessor.publish(aggregate.getEvents())`

{For update / approve / reject — prepend:}
0. Load aggregate: `queryService.fetchByIdOrHandleFailure(command.get{Id}(), traceId)`

**Injected dependencies:**
- `@PersistDomain DomainPersistenceService<{AggregateName}, String>`
- `SourceDataService<{AggregateName}SourceData>` (create/update only)
- `MessageProcessor`
- `{AggregateName}QueryService` (update/approve/reject only)

> 📎 Source: {REQ-NNN}

---
```

### 3d — Query Service

```markdown
### DDD-REQ-NNN — Query Service: {AggregateName}QueryService

The {Domain} system shall implement `{AggregateName}QueryService` in
`application/service/`. It shall inject `DomainRepository<{AggregateName}, String>`
via `@MongoDomainRepo`.

The `fetchByIdOrHandleFailure(String id, String traceId)` method (annotated
`@Observed`) shall return the aggregate or throw
`LoanProposalSourceDataValidationException` with a `{AggregateName}FailedEvent`
payload containing the localized not-found message.

**Behaviour — fetchByIdOrHandleFailure(id, traceId):** [PSEUDOCODE]

```pseudocode
fetchByIdOrHandleFailure(id, traceId):
  result = domainRepository.findById(id)  // Optional<{AggregateName}>

  IF result is empty THEN
    errors = Map.of(MessageKey.{ENTITY}.getKey(),
                    LocalizedMessage(key  = MessageKey.NOT_FOUND.getKey(),
                                     args = [id]))
    failureEvent = {AggregateName}FailedEvent.validationError(traceId, errors)
    THROW LoanProposalSourceDataValidationException(failureEvent)
  END IF

  RETURN result.value
```

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

### 3e — Application Mappers

```markdown
### DDD-REQ-NNN — Data Mapper: {AggregateName}DataMapper

The {Domain} system shall implement `{AggregateName}DataMapper` in
`application/mapper/` as a static utility class. It shall provide:
- `toCreationData(command, sourceData)` → `{AggregateName}CreationData`
- `toUpdateData(command, sourceData, existingAggregate)` → `{AggregateName}UpdateData`
- `toApprovalData(command)` → `{AggregateName}ApprovalData`
- `toRejectionData(command)` → `{AggregateName}RejectionData`

> 📎 Source: {REQ-NNN} [INFERRED]

---

### DDD-REQ-NNN — Command Mapper: {AggregateName}CommandMapper

The {Domain} system shall implement `{AggregateName}CommandMapper` in
`application/mapper/` as a static utility class. It shall map each HTTP
request DTO to its corresponding command object:
- `toCreateCommand(traceId, CreateRequest)` → `Create{AggregateName}Command`
- `toUpdateCommand(traceId, id, UpdateRequest)` → `Update{AggregateName}Command`
- `toApproveCommand(traceId, id, ApproveRequest)` → `Approve{AggregateName}Command`
- `toRejectCommand(traceId, id, reason)` → `Reject{AggregateName}Command`

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

---

## Section 4 — Presentation Layer

```markdown
## Presentation Layer

### DDD-REQ-NNN — Request DTO: Create{AggregateName}Request

The {Domain} system shall define `Create{AggregateName}Request` as an
immutable Java `record` in `presentation/controller/dto/`.

Fields with `@NotNull` / `@NotBlank` constraints derived from Phase 6
`PRESENTATION_VALID` rules:
- `{fieldName}` — `{type}` — {validation annotation} — {source REQ}
- ...

> 📎 Source: {REQ-NNN}

---

### DDD-REQ-NNN — Request DTO: Update{AggregateName}Request
### DDD-REQ-NNN — Request DTO: Approve{AggregateName}Request

...same pattern for each command's request DTO...

---

### DDD-REQ-NNN — REST Controller: {AggregateName}CommandController

The {Domain} system shall implement `{AggregateName}CommandController` in
`presentation/controller/`, extending `BaseApiController`. It shall inject
only `CommandBus`.

For each command endpoint the controller shall:
1. Read `trace_id` from `@RequestAttribute(MdcConstants.TRACE_ID)`.
2. Call `MDC.put("trace_id", trace_id)`.
3. Map the request to a command via `{AggregateName}CommandMapper`.
4. Dispatch via `commandBus.handle(command)`.
5. Return `ResponseEntity<ApiResponse>` with `HttpStatus.ACCEPTED` (202).

Endpoints:

| Method | Path | Command |
|--------|------|---------|
| POST | `/api/{resource-path}` | `Create{AggregateName}Command` |
| PUT | `/api/{resource-path}/{id}` | `Update{AggregateName}Command` |
| PUT | `/api/{resource-path}/{id}/approve` | `Approve{AggregateName}Command` |
| PUT | `/api/{resource-path}/{id}/reject` | `Reject{AggregateName}Command` |
{| PUT | `/api/{resource-path}/{id}/disburse` | `Disburse{AggregateName}Command` |}

{For reject endpoint using @RequestParam:}
The reject endpoint shall accept the rejection reason as a `@RequestParam`
string, not a request body.

> 📎 Source: {REQ-NNN, REQ-NNN}

---

### DDD-REQ-NNN — RabbitMQ Listener: {AggregateName}CommandListener

{Include only if the original EARS has queue-triggered operations.}

The {Domain} system shall implement `{AggregateName}CommandListener` in
`presentation/listener/`. For each queue-driven command it shall:
1. Annotate the handler method with `@RabbitListener(queues = RabbitMQConstants.{QUEUE})`.
2. Deserialize the message body: `JsonUtil.deserialize(message.getBody(), {Verb}{AggregateName}Command.class)`.
3. Dispatch: `commandBus.handle(command)`.

Exceptions shall NOT be caught here; RabbitMQ retry handles failures.

> 📎 Source: {REQ-NNN}

---
```

---

## Section 5 — Infrastructure Layer

### 5a — MongoDB Documents

```markdown
## Infrastructure Layer

### DDD-REQ-NNN — MongoDB Document: {EntityName}Document

The {Domain} system shall define `{EntityName}Document` in
`infrastructure/persistence/document/`, annotated `@Document(collection = "{collection}")`.

It shall expose a `toModel()` method returning the shared domain model class
`{EntityName}` via `JsonUtil.convert(this, {EntityName}.class)`.

Fields shall use `@Field` with snake_case names where they differ from the
Java field name.

**Behaviour — toModel():** [PSEUDOCODE]

```pseudocode
toModel():
  // @Field annotations map snake_case Mongo field names to Java camelCase fields
  // JsonUtil.convert uses Jackson ObjectMapper internally
  RETURN JsonUtil.convert(this, {EntityName}.class)
  // Result: shared domain model used by specifications, aggregate, and data mapper
```

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

One `DDD-REQ-NNN` per `SOURCE_DATA` entity identified in Phase 5.

### 5b — Repositories

```markdown
### DDD-REQ-NNN — Repository: {EntityName}Repository

The {Domain} system shall define `{EntityName}Repository` in
`infrastructure/persistence/repository/` extending
`MongoRepository<{EntityName}Document, String>`.

{Custom finder methods required by the source-data factory:}
- `{Optional<EntityNameDocument> findBy{Field}And{Condition}(...)}`

**Behaviour — repository query derivation:** [PSEUDOCODE]

```pseudocode
// Spring Data MongoDB derives queries from method names at startup

findById(id):
  RETURN db.{collection}.findOne({ _id: id })
  // Built-in from MongoRepository; returns Optional.empty() if not found

findBy{Field}(value):
  RETURN db.{collection}.findOne({ {field}: value })
  // Returns Optional<{EntityName}Document>

findBy{Field}And{Condition}(value, conditionValue):
  RETURN db.{collection}.findOne({ {field}: value, {condition}: conditionValue })
  // e.g. findByIdAndIsActiveTrue(id) → { _id: id, isActive: true }

findAll{EntityName}By{Field}(value):
  RETURN db.{collection}.find({ {field}: value })
  // Returns List<{EntityName}Document>; e.g. findAllByMemberId(memberId)
```

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

### 5c — Persistence Configuration

```markdown
### DDD-REQ-NNN — Persistence Configuration: {AggregateName}PersistenceConfig [INFERRED]

The {Domain} system shall define `{AggregateName}PersistenceConfig` in
`application/config/`. It shall declare a `@Primary @Bean` of type
`DomainPersistenceService<{AggregateName}, String>` using
`DefaultDomainPersistenceService`, providing the MongoDB collection name for
the aggregate.

This bean coexists with the `@PersistDomain`-annotated field on each handler.

> 📎 [INFERRED] — required by bits.ddd persistence wiring

---
```

### 5d — Messaging Configuration

```markdown
### DDD-REQ-NNN — Queue Configuration: {AggregateName}QueueConfig

The {Domain} system shall define `{AggregateName}QueueConfig` in
`infrastructure/messaging/config/`, declaring:

**Exchanges:**
- `{aggregate-name}.command.exchange` — topic exchange for inbound commands
- `{aggregate-name}.event.exchange` — fanout exchange for outbound domain events

**Queues (per event type):**
- `{aggregate-name}.created.queue` → bound to event exchange
- `{aggregate-name}.updated.queue` → bound to event exchange
- `{aggregate-name}.approved.queue` → bound to event exchange
- `{aggregate-name}.rejected.queue` → bound to event exchange
- `{aggregate-name}.failed.queue` → bound to event exchange
- Dead-letter queue per command queue

**RabbitMQRouteRegistry:** shall register routing keys for each domain event class.

> 📎 Source: {REQ-NNN} [INFERRED]

---
```

### 5e — Application Bootstrap

```markdown
### DDD-REQ-NNN — Bootstrap: {AggregateName}CommandApplication [INFERRED]

The {Domain} system shall define a `{AggregateName}CommandApplication` class
annotated `@SpringBootApplication`. The annotation-processor-driven bean
discovery shall ensure `@RegisterCommandHandler`, `@PersistDomain`, and
`@MongoDomainRepo` annotations are processed without requiring explicit
`scanBasePackages`.

> 📎 [INFERRED]

---
```

---

## Section 6 — Open Questions

```markdown
## Open Questions

List any requirements from the source EARS that could not be mapped to DDD
patterns, are ambiguous, or require domain expert clarification.

| ID | Source REQ | Question | Status |
|----|-----------|----------|--------|
| Q-1 | REQ-NNN | {Question text} | OPEN |
```

---

## Full File Skeleton

The generated output file shall have this top-level structure:

```markdown
# {Domain} — DDD/CQRS/ES EARS Specification

> [header block]

---

## Document Conventions
[conventions table]

---

## Cross-Cutting Requirements
[DDD-REQ-001 … DDD-REQ-NNN — unchanged cross-cutting REQs]

---

## Domain Layer
[DDD-REQ-NNN — Aggregate Root]
[DDD-REQ-NNN — Value Object(s)]
[DDD-REQ-NNN — Status Lifecycle]
[DDD-REQ-NNN — Validation Context]
[DDD-REQ-NNN — Specification(s)]
[DDD-REQ-NNN — Specification Composition]
[DDD-REQ-NNN — Domain Events]
[DDD-REQ-NNN — Failure Event]
[DDD-REQ-NNN — Message Keys]

---

## Application Layer
[DDD-REQ-NNN — Parameter Objects]
[DDD-REQ-NNN — Source Data DTO]
[DDD-REQ-NNN — Source Data Request Map]
[DDD-REQ-NNN — Source Data Service]
[DDD-REQ-NNN — Source Data Factory]
[DDD-REQ-NNN — Command Handler(s)]
[DDD-REQ-NNN — Query Service]
[DDD-REQ-NNN — Data Mapper]
[DDD-REQ-NNN — Command Mapper]

---

## Presentation Layer
[DDD-REQ-NNN — Request DTO(s)]
[DDD-REQ-NNN — REST Controller]
[DDD-REQ-NNN — RabbitMQ Listener (if applicable)]

---

## Infrastructure Layer
[DDD-REQ-NNN — MongoDB Document(s)]
[DDD-REQ-NNN — Repository(ies)]
[DDD-REQ-NNN — Persistence Configuration]
[DDD-REQ-NNN — Queue Configuration]
[DDD-REQ-NNN — Application Bootstrap]

---

## Open Questions
[table]
```
