# Phase Guide — EARS → DDD/CQRS/ES

Detailed decision logic, heuristics, and question templates for each phase.
Read the relevant section before executing that phase.

---

## Phase 1 — EARS Parsing Heuristics

### What to extract

**Entities (Table A)**
Scan every EARS statement for domain nouns. Include:
- Subject of a requirement (e.g. "the *Member*", "a *Loan Proposal*")
- Objects referenced in validation rules (e.g. "the *Loan Product* must be active")
- Data structures named in source citations

Exclude infrastructure nouns: `JWT`, `Filter`, `Logger`, `Scheduler`, `Queue`.

**Operations (Table B)**
Scan WHEN/IF clauses and REST/queue entry points for verbs:
- CRUD verbs: `Create`, `Update`, `Delete`, `Retrieve`
- Business operations: `Approve`, `Reject`, `Disburse`, `Settle`, `Cancel`
- Each distinct business operation becomes one row in Table B

**Validation Rules (Table C)**
Extract every EARS statement of the form:
- `If [condition], then the system shall reject / respond with error`
- `Where [pre-condition], the system shall verify`
- Guard clauses: `If already in DISBURSED status … reject`

Number them V-001, V-002, … for traceability in Phase 6.

**Cross-cutting (no DDD transformation needed)**
- Audit (`@PrePersist`, `@PreUpdate` patterns)
- Authentication / JWT
- Device authorization
- Optimistic locking
- Request size limits
- Logging / observability

---

## Phase 2 — Aggregate Design Heuristics

### How to suggest roles before asking the user

Apply these rules to form suggestions, then batch-confirm with the user:

| Signal | Suggested role |
|--------|---------------|
| Entity has a full lifecycle (created, updated, approved, rejected…) | `AGGREGATE_ROOT` |
| Entity is only referenced as a field on another entity and never persisted alone | `ENTITY` |
| Entity has no identity, is never mutated after assignment, is a data snapshot | `VALUE_OBJECT` |
| Entity is looked up from another service/collection using an ID from the command | `SOURCE_DATA` |
| Entity is a static master-data record (e.g. Country, Office, LoanProduct) read at command time | `SOURCE_DATA` |
| Entity is a list of child items stored inside the aggregate document | `ENTITY` (embedded) |

### Example batch question format (present as a table, not individual questions)

```
I found these domain entities. Please confirm or override the suggested role for each:

| Entity            | Suggested Role  | Options                                              |
|-------------------|-----------------|------------------------------------------------------|
| LoanProposal      | AGGREGATE_ROOT  | AGGREGATE_ROOT / ENTITY / VALUE_OBJECT / SOURCE_DATA |
| Member            | SOURCE_DATA     | AGGREGATE_ROOT / ENTITY / VALUE_OBJECT / SOURCE_DATA |
| LoanProduct       | SOURCE_DATA     | AGGREGATE_ROOT / ENTITY / VALUE_OBJECT / SOURCE_DATA |
| ProposalInfo      | VALUE_OBJECT    | AGGREGATE_ROOT / ENTITY / VALUE_OBJECT / SOURCE_DATA |
| ApprovalInfo      | VALUE_OBJECT    | AGGREGATE_ROOT / ENTITY / VALUE_OBJECT / SOURCE_DATA |
| ProjectInstallmentAmount | ENTITY   | AGGREGATE_ROOT / ENTITY / VALUE_OBJECT / SOURCE_DATA |
```

Use the `AskQuestion` tool with `allow_multiple: false` per entity, or present
the whole table as a single message and ask the user to reply with overrides.

---

## Phase 3 — Command Design Heuristics

### Naming convention

```
{Verb}{AggregateName}Command
{Verb}{AggregateName}CommandHandler
```

Standard verbs: `Create`, `Update`, `Approve`, `Reject`, `Disburse`, `Cancel`,
`Settle`, `Submit`, `Complete`.

### Auto-suggest rules

| EARS operation pattern | Suggested command | HTTP method |
|------------------------|------------------|-------------|
| "create / submit a new X" | `CreateXCommand` | `POST /api/xs` |
| "update / modify an existing X" | `UpdateXCommand` | `PUT /api/xs/{id}` |
| "approve X" | `ApproveXCommand` | `PUT /api/xs/{id}/approve` |
| "reject X" | `RejectXCommand` | `PUT /api/xs/{id}/reject` |
| "disburse X" | `DisburseXCommand` | `PUT /api/xs/{id}/disburse` |

### Entry point detection

- If the EARS references a REST controller → add REST entry point
- If the EARS references a queue consumer or async notification → add RabbitMQ entry point
- Both can exist for the same command

### Handler anatomy (use as reference when generating REQs)

```java
@RegisterCommandHandler
public class CreateXCommandHandler implements CommandHandler<CreateXCommand> {
    // 1. sourceDataService.getSourceData(entityTypeMap)  — fetch snapshots
    // 2. LoanProposalDataMapper.toCreationData(cmd, src) — assemble param object
    // 3. X.create(creationData)                          — mutate aggregate
    // 4. persistenceService.persist(x)                   — save
    // 5. messagingProcessor.publish(x.getEvents())       — publish events
}
```

For update/approve/reject handlers, step 0 is:
```java
// 0. queryService.fetchByIdOrHandleFailure(id, traceId) — load aggregate
```

---

## Phase 4 — Event Design Heuristics

### Naming convention

```
{AggregateName}{PastTenseVerb}Event
```

Examples: `LoanProposalCreatedEvent`, `LoanProposalApprovedEvent`,
`LoanProposalDisbursedEvent`.

All failure paths share one failure event: `{AggregateName}FailedEvent`.
This is always from `com.bits.ddd.contracts.{domain}.event.*` — never define locally.

### Event mapper pattern

```java
// domain/mapper/{AggregateName}EventMapper.java
public class LoanProposalEventMapper {
    public static LoanProposalCreatedEvent toCreatedEvent(LoanProposal p) { ... }
    public static LoanProposalApprovedEvent toApprovedEvent(LoanProposal p) { ... }
}
```

The aggregate calls `addEvent(mapper.toXxxEvent(this))` at end of each state
transition method. Handler calls `messagingProcessor.publish(aggregate.getEvents())`.

---

## Phase 5 — Source Data Heuristics

### EntityType key conventions

Source data entities are fetched via `SourceDataService.getSourceData(Map<String,String>)`.
The map key is an `EntityType` string constant; the value is the fetch ID.

Standard keys in this project (from `application/service/EntityType.java`):

| EntityType key | Fetch ID source |
|---------------|-----------------|
| `"EMPLOYEE"` | `command.getProposedCOId()` |
| `"MEMBER"` | `command.getMemberId()` |
| `"LOAN_PRODUCT"` | `command.getLoanProductId()` |
| `"OFFICE"` | `command.getOfficeId()` |
| `"LOAN_SCHEME"` | `command.getLoanSchemeId()` |
| `"PROJECT"` | `command.getProjectId()` |
| `"LOAN_ACCOUNT"` | `command.getMemberId()` (member's accounts) |
| `"PROJECT_INSTALLMENT_AMOUNT"` | `command.getProjectId()` |
| `"COUNTRY"` | hardcoded `"BD"` |

### Conditional fetch (Update pattern)

For update commands, only include a source entity in the map when its
corresponding command field is non-null:

```java
Map<String, String> map = new HashMap<>();
putIfNonNull(map, EntityType.EMPLOYEE, command.getProposedCOId());
putIfNonNull(map, EntityType.MEMBER,   command.getMemberId());
// ...
return Map.copyOf(map);
```

Ask the user: for this new domain's update command, which source entities are
conditionally fetched vs. always required?

### Source data error pattern

If any fetch fails, the source data service throws:
```java
LoanProposalFailedEvent.sourceDataError(traceId, LoanErrorCode.SOURCE_DATA_ERROR, errors)
// → wrapped in LoanProposalSourceDataValidationException
```

---

## Phase 6 — Validation Decision Tree

For each validation rule V-NNN, ask the user to classify using this tree:

```
Is the rule about INPUT FORMAT (field required, regex, range)?
  YES → PRESENTATION_VALID (@NotNull / @NotBlank / @Pattern on request record)

Is the rule about AGGREGATE STATE (must be in status X before this operation)?
  YES → HANDLER_GUARD (if-check at start of aggregate method)

Is the rule about DOMAIN INVARIANT (business rule that applies on every
  create AND update, involving data from source snapshots)?
  YES → DOMAIN_SPECIFICATION (Specification<ValidationContext>)
```

### Domain Specification anatomy

```java
// domain/specification/rules/{Rule}Specification.java
public class MemberIdentitySpecification<T extends ValidationContext>
        implements Specification<T> {

    @Override
    public Map<String, LocalizedMessage> validate(T context) {
        MemberContext ctx = (MemberContext) context;
        Map<String, LocalizedMessage> errors = new HashMap<>();
        if (/* rule violated */) {
            errors.put(MessageKey.ENTITY.getKey(),
                LocalizedMessage.builder()
                    .key(MessageKey.RULE_FAILED.getKey())
                    .args(new String[]{ /* dynamic values */ })
                    .build());
        }
        return errors;
    }
}
```

Specifications are composed in the aggregate's static `validateX` method:
```java
Specification<ValidationContext> spec =
    new RuleASpecification<>()
        .and(new RuleBSpecification<>())
        .and(new RuleCSpecification<>());
return spec.validate(context);
```

### Validation context anatomy

```java
// domain/specification/context/{AggregateName}ValidationContext.java
public record {AggregateName}ValidationContext(
    Member member,
    LoanProduct loanProduct,
    /* all source-data entities needed by any spec */ )
    implements MemberContext, LoanProductContext, /* other context interfaces */ {}
```

Each context interface declares the subset of source-data entities it needs.

### Handler guard pattern

```java
public void approve(LoanProposalApprovalData data) {
    if (this.status != DomainStatus.CREATED && this.status != DomainStatus.UPDATED) {
        FailureMessage failureEvent = LoanProposalFailedEvent.validationError(
            data.getTrace_id(),
            Map.of(MessageKey.ENTITY.getKey(),
                LocalizedMessage.builder().key(MessageKey.INVALID_STATE.getKey()).build())
        );
        throw new LoanProposalSourceDataValidationException(failureEvent);
    }
}
```

---

## Phase 7 — Status Lifecycle Heuristics

### Standard DomainStatus values (from bits.ddd)

`CREATED`, `UPDATED`, `APPROVED`, `REJECTED`

These map directly to `DomainStatus` enum from `com.bits.ddd.shared.domain.enums`.
No local enum needed for these.

### Domain-specific extensions

Any status not in the standard set (e.g. `DISBURSED`, `SETTLED`, `CANCELLED`,
`AWAITING_DISBURSEMENT`, `VALIDATION_FAILED`) must be added to a local enum:

```java
// domain/enums/{AggregateName}Status.java
public enum {AggregateName}Status {
    DISBURSED,
    AWAITING_DISBURSEMENT,
    FAILED_TO_DISBURSE
}
```

Note: The aggregate still uses `this.status` (of type `DomainStatus` from
`AggregateRoot`) for the standard states. Local status enums are used for
domain-specific reporting/query-side status values.

### Transition table format to confirm with user

```
| From State      | Command / Event       | To State         |
|-----------------|----------------------|------------------|
| (new)           | CreateXCommand        | CREATED          |
| CREATED/UPDATED | UpdateXCommand        | UPDATED          |
| CREATED/UPDATED | ApproveXCommand       | APPROVED         |
| CREATED/UPDATED | RejectXCommand        | REJECTED         |
| APPROVED        | DisburseXCommand      | DISBURSED        |
```

---

## Phase 8 — Output Generation Rules

### Step 0 — Traceability Audit (run before writing)

1. Collect all REQ-NNN identifiers from the input EARS file into a flat list.
2. Walk the draft DDD-REQ set and build a set of all cited REQ-NNNs.
3. Compute uncited = input list − cited set.
4. For each uncited REQ:
   a. If it maps to an existing DDD-REQ, append it to that REQ's source citation.
   b. If it needs a new DDD-REQ, create one now (assign the next DDD-REQ number).
   c. If it cannot be mapped (pure infra / third-party), add it to Open Questions
      with `Status: UNMAPPED` and a one-line reason.
5. Repeat until uncited set is empty. Only then proceed to write the file.

### Steps 1–7 — Writing the file

1. Read [OUTPUT-TEMPLATE.md](OUTPUT-TEMPLATE.md) in full before writing.
2. Use the DDD-REQ-NNN numbering scheme for all new requirements.
3. Every DDD requirement must cite at least one original `REQ-NNN` using
   `📎 Source: REQ-NNN` — use multiple citations when a DDD REQ consolidates
   several original REQs.
4. Cross-cutting requirements are copied verbatim from the original EARS
   (renumbered as `DDD-REQ-001` etc.) with `📎 Source: REQ-NNN`.
5. Do not invent requirements not traceable to the input EARS or to the
   mandatory bits.ddd infrastructure pattern.
6. Mandatory infrastructure REQs (that bits.ddd always requires but may not be
   explicitly in the EARS) are added and marked `[INFERRED]`.
7. Present the output file path to the user and confirm before writing.
