---
name: ears-to-ddd
description: >-
  Converts an EARS (Easy Approach to Requirements Syntax) specification from a
  layered-architecture project into a new DDD/CQRS/Event-Sourcing EARS file
  using the bits.ddd library patterns from this project. Guides the user through
  batched architectural decisions (aggregate design, commands, events, source
  data, validation, status lifecycle) then generates the output file. Use when
  the user says "convert EARS to DDD", "generate DDD EARS from <file>",
  "/ears-to-ddd <file>", or "map this EARS spec to DDD architecture".
disable-model-invocation: true
---

# EARS → DDD/CQRS/ES Skill

Converts a layered-architecture EARS spec into a DDD/CQRS/ES EARS spec using
this project's **bits.ddd** patterns. Decisions are collected in batches, then
a single output `.md` file is generated.

## Quick Start

1. User provides the path to the input EARS file.
2. Read the file in full.
3. Execute Phases 1–8 in order. Do **not** skip a phase.
4. Write the output file at `docs/{domain-name}-DDD-EARS.md` (or the path the
   user specifies) using the template in [OUTPUT-TEMPLATE.md](OUTPUT-TEMPLATE.md).

For detailed decision logic and question templates read
[PHASE-GUIDE.md](PHASE-GUIDE.md) before each phase.

---

## Architecture Anchor

This skill maps everything to the **bits.ddd command-side service pattern**
documented in `AGENTS.md` and `docs/blueprint/ARCHITECTURE-RULES.md`.
Key contracts at a glance:

| Concern | bits.ddd pattern |
|---------|-----------------|
| Aggregate | `extends AggregateRoot<String>`; `@Document` |
| Command handler | `implements CommandHandler<C>`; `@RegisterCommandHandler`; `@Service` |
| Persistence | `@PersistDomain DomainPersistenceService<A, String>` |
| Source data | `SourceDataService<SourceDataDTO>.getSourceData(entityTypeMap)` |
| Messaging | `MessageProcessor.publish(aggregate.getEvents())` |
| Query | `DomainRepository<A, String>` via `@MongoDomainRepo` |
| Failure | `LoanProposalFailedEvent` + `LoanProposalSourceDataValidationException` |
| Validation | `Specification<ValidationContext>` chain in aggregate |
| Value objects | Immutable Java `record`; `@JsonFormat` on `LocalDateTime` |
| Status | `DomainStatus` + optional domain-specific enum extension |

---

## Phase 1 — Parse EARS

Read the entire input EARS file. Extract and present three tables to the user
before asking any questions:

**Table A — Entities** (all domain nouns found: e.g. Member, LoanProduct, Office)

**Table B — Operations** (all verbs/use-cases: e.g. Create Loan Proposal,
Approve Loan Proposal, Disburse Loan)

**Table C — Validation Rules** (all IF/WHEN…SHALL reject/fail clauses:
e.g. "If member is blacklisted, reject disbursement")

Also note cross-cutting concerns found (audit, auth, locking, logging) — these
do NOT need DDD decisions; document them as infrastructure/presentation concerns
in the output.

See [PHASE-GUIDE.md § Phase 1](PHASE-GUIDE.md) for extraction heuristics.

---

## Phase 2 — Aggregate Design (batched)

Present Table A to the user. For **each** entity ask them to assign one role:

| Role | Meaning | bits.ddd mapping |
|------|---------|-----------------|
| `AGGREGATE_ROOT` | Top-level consistency boundary; persisted independently | `extends AggregateRoot<String>`; `@Document` |
| `ENTITY` | Owned by an aggregate; has identity but no independent lifecycle | field on aggregate |
| `VALUE_OBJECT` | Immutable, no identity | Java `record` in `domain/value/` |
| `SOURCE_DATA` | Fetched from another service/collection at command time; never mutated | document + repo in infra; factory entry |

Use `AskQuestion` for each entity (or a grouped batch if the list is large).
Record decisions in a working map before continuing.

See [PHASE-GUIDE.md § Phase 2](PHASE-GUIDE.md) for heuristics on inferring
likely roles.

---

## Phase 3 — Command Design (batched)

Present Table B to the user. For each operation collect:

- **Command class name** — convention: `{Verb}{AggregateName}Command`
  (e.g. `CreateLoanProposalCommand`). Comes from `com.bits.ddd.contracts.{domain}.command.*` — do NOT define locally.
- **Target aggregate root** — which aggregate this command acts on.
- **Handler class name** — `{Verb}{AggregateName}CommandHandler` in
  `application/commandhandler/`.
- **Entry points** — REST (`POST`/`PUT`) and/or RabbitMQ listener.
- **HTTP method + path** — e.g. `POST /api/loan-proposals`.

Use `AskQuestion` to confirm or override the auto-suggested names.

---

## Phase 4 — Event Design (batched)

For each command from Phase 3, collect the domain event emitted on success.
Convention: `{AggregateName}{PastTense}Event`
(e.g. `LoanProposalCreatedEvent`, `LoanProposalApprovedEvent`).

Also confirm: all failure paths use `{AggregateName}FailedEvent`
(from `com.bits.ddd.contracts.{domain}.event.*`).

Use `AskQuestion` to confirm event names in a single batch.

---

## Phase 5 — Source Data (ask each)

For every entity marked `SOURCE_DATA` in Phase 2, ask the user:

1. **EntityType key** — the string constant used in the source-data map
   (e.g. `"EMPLOYEE"`, `"MEMBER"`, `"LOAN_PRODUCT"`). Defined in local
   `application/service/EntityType.java` or the shared contracts.
2. **ID source** — does the fetch ID come from a command field (name the field)
   or is it hardcoded (give the value)?
3. **Repository name** — the `MongoRepository` that reads this entity
   (e.g. `MemberRepository`).

Also ask: does this entity require a conditional fetch (only when the
corresponding command field is non-null, like the Update command pattern)?

---

## Phase 6 — Validation Mapping (ask each)

For every rule in Table C, present the rule text and ask the user to classify:

| Type | Where it lives | bits.ddd element |
|------|---------------|-----------------|
| `DOMAIN_SPECIFICATION` | Domain invariant checked on every create/update | `Specification<ValidationContext>` in `domain/specification/rules/` |
| `HANDLER_GUARD` | State/status pre-condition checked at start of aggregate method | `if (status != ...)` guard inside aggregate method |
| `PRESENTATION_VALID` | Input format / required field | `@NotNull`/`@NotBlank`/`@Valid` on request record DTO |

See [PHASE-GUIDE.md § Phase 6](PHASE-GUIDE.md) for the decision tree.

---

## Phase 7 — Status Lifecycle (batched)

Present all status-related states found in the EARS. Ask the user:

1. Which states are standard `DomainStatus` values (`CREATED`, `UPDATED`,
   `APPROVED`, `REJECTED`)?
2. Which states are domain-specific extensions that need a local enum in
   `domain/enums/{AggregateName}Status.java`?
3. What are the valid state transitions (which commands move between which states)?

---

## Phase 8 — Generate DDD EARS Output

Using all collected decisions, write the output file. Follow the full template
in [OUTPUT-TEMPLATE.md](OUTPUT-TEMPLATE.md).

Rules:
- Every DDD requirement traces back to at least one original `REQ-NNN` via
  `📎 Source: REQ-NNN`.
- Cross-cutting concerns from Phase 1 are preserved verbatim under
  `## Cross-Cutting Requirements` (they need no DDD transformation).
- REQ numbering in the output is independent (starts fresh: `DDD-REQ-001`).
- Group requirements by layer: Domain → Application → Presentation → Infrastructure.
- **Pseudocode is mandatory** for: aggregate method bodies (all `HANDLER_GUARD` checks
  and state transitions), domain specification `validate()` bodies, source data service
  `getSourceData()`, query service `fetchByIdOrHandleFailure()`, and infrastructure
  `toModel()` + repository finder methods. Use Java-adjacent style — no imports, no type
  declarations; readable keywords only: `IF/THEN/ELSE/END IF`, `FOR EACH`, `RETURN`,
  `THROW`. Tag each block with `[PSEUDOCODE]` in its heading.
- Before writing the file, perform a **traceability completeness check**: list every
  REQ-NNN from the input EARS, then confirm each appears in at least one
  `📎 Source: REQ-NNN` citation somewhere in the output. For any REQ not yet covered,
  either append it to the nearest DDD-REQ's source list or create a new DDD-REQ for it.
  Do NOT write the file until coverage is 100%.
- If a REQ cannot be mapped to any DDD layer (e.g. purely infrastructure or third-party
  concern), add it to the **Open Questions** table with `Status: UNMAPPED` and the reason.

---

## Supporting Files

- [PHASE-GUIDE.md](PHASE-GUIDE.md) — heuristics, question templates, decision
  trees for each phase.
- [OUTPUT-TEMPLATE.md](OUTPUT-TEMPLATE.md) — complete output file structure
  and per-section REQ templates.
