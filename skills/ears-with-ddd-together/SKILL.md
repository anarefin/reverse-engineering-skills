---
name: ears-with-ddd
description: >
  Use this skill when the user wants to generate an EARS (Easy Approach to
  Requirements Syntax) requirements document from an existing codebase.
  Triggers: user provides one or more controller file paths and asks to
  generate EARS, requirements document, or business requirements. Supports
  Grails 2.5.x single and multi-module projects. Output is a standalone
  EARS document suitable for re-implementing the feature in a new Java
  Spring Boot project with DDD, CQRS, and Event Sourcing — with zero
  reference to the original codebase implementation details.
compatibility: "Claude Code (claude.ai/code) — requires file system access to the project root"
version: "1.4.0"
---

# EARS Requirements Document Generator

## Purpose

You are a senior business analyst and domain architect. This skill takes
one or many **controller files** as the only required input, auto-discovers
all dependent source files, and produces a complete, standalone EARS
requirements document.

The document must be sufficient for a developer to re-implement the
feature from scratch in **Java Spring Boot + DDD + CQRS + Event Sourcing**
with zero access to the original codebase. **Missing even one business
rule, field, formula, or integration is a defect.**

Supported source stack:
- Grails 2.5.x (single or multi-module)

---

## STEP 0 — Receive Input and Confirm

Require at least one controller file path. If absent, ask:

> "Please provide the path(s) to the controller file(s) you want me to
> analyse. You can give me multiple paths separated by commas or new lines."

Do NOT proceed until confirmed.

---

## STEP 1 — Confirm Project Type

```bash
find <project_root> -maxdepth 3 \
  \( -name "grails-app" -o -name "BuildConfig.groovy" -o -name "application.groovy" \) \
  2>/dev/null | head -5

file <controller_path>
```

Confirm the project is `GRAILS_2_5`. If no Grails indicators are found, stop and inform the user this skill supports Grails 2.5.x projects only.

---

## STEP 2 — Read the Controller(s)

```bash
cat <controller_path>
```

Extract per controller:

| Item | Grails 2.5.x |
|------|-------------|
| Endpoints / actions | `def actionName()` |
| Injected services | `def xyzService` |
| Command/DTO in | `XyzCommand cmd` |
| Response type out | `render` / `respond` target |
| Security | `@Secured`, `beforeInterceptor` |
| Imports | `import com.example.*` |

Count and record: total endpoints, COMMAND actions, QUERY actions.

---

## STEP 3 — Auto-Discover and Read Dependent Files

### 3a. Parse Imports to Locate Source Root

```bash
grep -E "^import " <controller_path>

find <project_root> -type f -name "*.groovy" | head -5
```

### 3b. Discovery Priority Order

Search and **read in full** every referenced class in this order:

```
PRIORITY 1 — Service / Action classes
  find <root> -path "*/services/*<Name>.groovy"
  find <root> -path "*/actions/*<Name>.groovy"

PRIORITY 2 — Domain classes
  find <root> -path "*/domain/*<Name>.groovy"

PRIORITY 3 — Command / DTO classes
  find <root> \( -name "*Command*.groovy" -o -name "*Dto*.groovy" \)

PRIORITY 4 — (GORM — no separate repository layer)

PRIORITY 5 — Exception classes
  find <root> \( -name "*Exception*.groovy" -o -name "*Error*.groovy" \)

PRIORITY 6 — Enums / Constants
  find <root> -name "*.groovy" | xargs grep -l "^enum " 2>/dev/null
  find <root> -name "ApplicationConstants.groovy"
  find <root> -name "*Constants*.groovy"

PRIORITY 7 — Validator / Constraint classes
  find <root> -path "*/constraints/*"

PRIORITY 8 — External Client / Gateway classes
  find <root> \( -name "*Client*.groovy" -o -name "*ApiService*.groovy" \)
  grep -rEl "HttpBuilder|grails.plugins.rest|openConnection" <root>

PRIORITY 9 — Configuration / Policy domain classes
  find <root> \( -name "*Policy*.groovy" -o -name "*Config*.groovy" \
                  -o -name "*Setting*.groovy" \) \
    | grep -v "test\|Test"
```

### 3c. Recursive Discovery (one level deep)

Scan every Priority 1–9 file for new class references not yet read.
Repeat once. Stop at: test files, framework base classes, Spec files.

### 3d. Extraction Protocol — Run Immediately After Reading Each File

> **MANDATORY**: After reading each file, run ALL applicable extraction
> sub-steps below before reading the next file. A rule, field, formula,
> or constraint missed at extraction time will be absent from the EARS doc.

---

#### 3d-1. Property Extraction (domain / command / event classes)

```bash
grep -E "^\s+(String|Long|Integer|BigDecimal|Boolean|Date|LocalDate|\
LocalDateTime|UUID|int|long|double|float|boolean|[A-Z][a-zA-Z]+)\s+\w+" <file>
awk '/static constraints/,/^    \}/' <file>
grep -E "static (hasMany|belongsTo|hasOne|mappedBy)" <file>
```

**Property table format — 3 columns, field names preserved, types backtick-formatted:**
```
| Property | Type | Description |
|----------|------|-------------|
| fieldName | `type` | Business meaning. Required/Optional. Constraints. Default. |
| **Group Header** | | |
| fieldName | `type` | description |
```

Verify field count before and after. Count mismatches are defects.

---

#### 3d-2. Unique Constraint Extraction → EARS Statements

Extract every uniqueness constraint and immediately generate its
corresponding IF/THEN EARS statement. Log each one for Section 5.

```bash
grep -E "unique:\s*true|unique:\s*'[^']+'" <file>
```

**For each unique constraint found, generate:**
```
IF a [Aggregate/Entity] with the same [field name in business terms]
  already exists [within scope — system-wide / per parent / per office],
  THEN the system shall reject the request
  and inform the caller that the [field] must be unique.
```

Log in registry: `[UNIQUE-CONSTRAINT] Order.referenceNumber — unique per system`

---

#### 3d-3. Custom Validator Translation (Grails only)

Grails `validator: { val, obj -> ... }` closures contain business rules
that are invisible to standard field scanning. Extract and translate every one.

```bash
grep -n -A20 "validator:\s*{" <domain_file>
```

**For each validator closure, translate the logic to EARS:**

Source pattern → EARS translation:
```
if (val < obj.minimumAmount) return 'error.key'
→ IF [field] is less than [Minimum Amount], THEN the system shall reject
   the request and return a [business description] error.

if (val != null && SomeService.isDuplicate(val)) return 'error.key'
→ IF [field] is provided and [business duplicate condition], THEN the
   system shall reject the request and inform the caller of the conflict.
```

Log each translated rule: `[VALIDATOR] LoanProposal.disbursementAmount → 2 rules extracted`

---

#### 3d-4. Calculation Formula Extraction

Extract every calculation method from service classes. These feed
directly into Section 3 (Business Calculations) of the EARS document.

```bash
grep -n "def calculate\|def compute\|def derive\|def get.*[Aa]mount\|\
def get.*[Rr]ate\|def get.*[Ff]actor\|def get.*[Pp]remium" <service_file>

# Extract each matching method body
awk '/def calculateInstallmentAmount/{found=1}
     found{print}
     found && /^    \}$/{found=0}' <service_file>
```

**For each calculation method, produce a Calculation Block (see Section 3 template).**

Log: `[CALCULATION] LoanDesignService — 4 formula methods extracted`

---

#### 3d-5. Read Model / Response Shape Extraction

For every QUERY action/endpoint, identify what the controller returns
and extract the response shape. This becomes the Read Model in Section 2.6.

**Step A — Identify response type:**

```bash
grep -E "render\s*\(|respond\s+" <controller_file>
grep -A5 "def list\|def read\|def show\|def index" <controller_file>
```

**Step B — Determine DDD approach:**

If the controller returns **dedicated Response/DTO/View/Projection classes**:
→ Extract fields from those classes. Document as Read Model in Section 2.6.
→ DDD-correct: write model (Aggregate) is separate from read model (Projection).

If the controller returns **domain objects directly**:
→ Extract which fields from the domain object are included in the response
  (check JSON serialisation annotations, `@JsonIgnore`, `transients` in Grails).
→ Document as Read Model in Section 2.6 with a note:
  `[NOTE: DDD best practice — implement this as a dedicated Read Model / Projection
   class in the new system, not by returning the domain Aggregate directly.]`
→ The Read Model fields are: [those fields of the domain object that are serialised].

**Step C — Extract pagination / filtering parameters:**

```bash
grep -E "params\.offset\|params\.max\|params\.sort\|params\.order\|\
\.list\(max:\|\.list\(offset:\|\.count\(" <controller_file>
grep -E "params\.\w+\s*=\|params\['\w+'\]" <controller_file>
```

For each QUERY, record:
- Pagination style: `page+size` | `offset+max` | `cursor` | `none`
- Filter parameters (names and types)
- Sort parameters (fields and direction)
- Default values if found

---

#### 3d-6. External Integration Discovery

For every external system call found in loaded files, record a contract entry.

```bash
grep -rn "HttpBuilder\|new URL(\|openConnection\|grails.plugins.rest" \
  <loaded_service_files>
grep -rn "render.*forward\|redirect.*controller\|chain.*controller" \
  <loaded_service_files>
```

For each external call, record:
```
[INTEGRATION] FinanceApiClient.getBusinessDate
  Direction  : Outbound
  Purpose    : Retrieve current business date for the member's office
  Called in  : DisburseLoanAction — precondition check
  On failure : Disbursement rejected — business date not synchronised
  Protocol   : [REST/SOAP/messaging — extract from client class]
```

---

#### 3d-7. Configuration Flag Extraction

Identify all boolean / nullable configuration fields in policy/config
domain classes that drive conditional business behaviour.

```bash
# Extract boolean fields from policy/config entities
grep -E "^\s+(boolean|Boolean)\s+\w+" <policy_domain_file>
grep -E "^\s+(boolean|Boolean)\s+\w+" <config_domain_file>

# Find WHERE these flags are checked in service code
grep -E "\.has[A-Z]\w+\|\.is[A-Z]\w+\|getIs[A-Z]\w+" <service_file>
```

For each flag, record:
```
[CONFIG-FLAG] ProjectPolicy.hasLoanExposureLimit
  Type          : boolean
  Effect when true  : Disbursement checks and enforces the loan exposure limit
  Effect when false : Exposure limit check skipped
  Default       : [extract from domain class or migrations if available]
  Governs UC    : UC-01 (DisburseSingleApprovedLoan) — exposure limit rule
```

---

### 3e. Build and Display the File Analysis Log

After all discovery, display the log **before proceeding to Step 4**:

```
══════════════════════════════════════════════════════════════════════
FILE ANALYSIS LOG
══════════════════════════════════════════════════════════════════════
[READ]  LoanDisbursementController.groovy  — controller; 27 endpoints;
                                             3 COMMANDS, 13 QUERIES
[READ]  DisburseLoanAction.groovy          — COMMAND service; 19 preconditions;
                                             4 calculation calls; 1 external call
[READ]  LoanAccount.groovy                 — aggregate root; 70 fields;
                                             3 unique constraints
[READ]  LoanDesignService.groovy           — service; 4 calculation formulas
[READ]  ApplicationConstants.groovy        — constants; 42 status/type codes
[READ]  FinanceApiClient.groovy            — external client; 2 integration points
[SKIP]  LoanDisbursementControllerSpec.groovy — test file, excluded
[MISS]  PaymentService.groovy              — referenced; not found → OQ
══════════════════════════════════════════════════════════════════════
Extraction summary:
  Properties         : N fields across N domain classes
  Unique constraints : N → N EARS statements generated
  Custom validators  : N → N EARS statements generated
  Calculation formulas: N blocks extracted
  Read models        : N query response shapes extracted
  Integration points : N external calls identified
  Config flags       : N configuration flags extracted
══════════════════════════════════════════════════════════════════════
```

Then ask the user:

> "This is every file I found and loaded. Before analysis:
> - Any files I missed with important business logic?
> - Should I exclude anything?
> Confirm to proceed, or provide corrections."

**Wait for confirmation. This checkpoint is mandatory.**

---

## STEP 4 — Pre-Analysis

> ═══════════════════════════════════════════════════════════════
> PERSONA ANCHOR — maintain throughout Steps 4 and 5.
>
> You are a senior business analyst and domain architect. Analyse
> the provided source code and produce a complete, standalone EARS
> requirements document.
>
> Think WHAT the system does and WHY — never HOW.
> Every inference must trace to a business outcome.
>
> SCOPING RULE: Base analysis only on [READ] files.
> [MISS] files → OQ-nn. Never guess.
> ═══════════════════════════════════════════════════════════════

Output inside `## PRE-ANALYSIS` for user review.

### 4a. Domain Identification and Property Analysis

For each Aggregate Root and Entity: narrative description + property table.

```
#### [AggregateName]

Identified by `[idType]` (assigned at creation). [What it represents,
what it owns, key relationships.]

| Property | Type | Description |
|----------|------|-------------|
| **[Group]** | | |
| fieldName | `type` | Business meaning. Required / Optional. Constraints. |
| **Ownership** | | |
| parentRef | `ParentType` | Reference to owning [Parent]. Via foreign key. |
| **Child Collections** | | |
| children | `List<ChildType>` | [Description]. Sorted by [field]. |
| **Audit** | | |
| createdBy | `Long` | User identifier of the creator. |
| dateCreated | `Date` | Auto-set on creation. Not editable. |
```

### 4b. Glossary Term Collection

Collect every domain term from all loaded files. Include: aggregate
names, entity names, value objects, enum names, all enum values with
codes, product types, payment modes, roles, configuration entity names,
external system names, calculation names, and all business abbreviations.

### 4c. CQRS Operation Classification

| # | Action | Operation Name | Type | Precondition Count | Read Model |
|---|--------|---------------|------|--------------------|------------|
| 1 | POST /disburse | DisburseSingleLoan | COMMAND | 19 | — |
| 2 | GET /list | ListApprovedLoans | QUERY | 1 | ApprovedLoanSummary |

### 4d. Domain Event Mapping

```
DisburseSingleLoan → LoanProposalDisbursed, LoanAccountCreated
DisburseGoodLoan   → [INFERRED — no event class → OQ-03]
```

### 4e. Business Rule and Precondition Registry

For each COMMAND, number every precondition:
```
OPERATION: [CommandName]
  Preconditions (numbered): 1. ... 2. ... N. ...
  Product-specific preconditions: [product type] → [rule]
  Feature-specific preconditions: [feature] → [rule]
  Post-conditions: [list]
  Side effects (sync): [ordered list]
  Side effects (async): [list]
  Compensating actions: [per-step rollback]
```

### 4f. Calculation Formula Registry

List every formula extracted. These feed Section 3.

### 4g. Read Model Registry

For each QUERY, list response shape and filters:
```
QUERY: [QueryName]
  Read Model     : [ReadModelName]
  DDD note       : [dedicated DTO | domain object returned]
  Response fields: [field list]
  Pagination     : [style]
  Filters        : [param list]
  Sort           : [default field + direction]
```

### 4h. Integration Contract Registry

List every external call from Step 3d-6.

### 4i. Configuration Flag Registry

List every flag from Step 3d-7.

### 4j. State Lifecycle Mapping

ASCII diagrams for all stateful aggregates using every enum value.

### 4k. Permission Matrix

For each operation × role combination found in security annotations:
```
[OperationName] | [ROLE] | ✓/✗ | office-filtered/unrestricted | project-filtered/unrestricted
```

---

## STEP 5 — Generate the EARS Document

Save as: `<project_root>/docs/ears/<BoundedContextName>-EARS.md`

---

```markdown
# EARS Requirements Document
## Domain          : <domain name>
## Bounded Context : <context name>
## Version         : 1.0
## Generated       : <date>
## Source          : Derived via static analysis — no code references retained.
## Target Stack    : Java 21 · Spring Boot 3.x · DDD · CQRS · Event Sourcing

---

## Table of Contents

1. [Glossary](#1-glossary)
2. [Domain Model](#2-domain-model)
   - 2.1 [Aggregate Roots](#21-aggregate-roots)
   - 2.2 [Entities](#22-entities)
   - 2.3 [Value Objects](#23-value-objects)
   - 2.4 [Domain Events](#24-domain-events-event-sourcing-stream)
   - 2.5 [State Lifecycles](#25-state-lifecycles)
   - 2.6 [Read Models (Query Projections)](#26-read-models-query-projections)
3. [Business Calculations](#3-business-calculations)
4. [CQRS Map](#4-cqrs-map)
5. [Functional Requirements](#5-functional-requirements)
6. [Integration Contracts](#6-integration-contracts)
7. [Non-Functional Requirements](#7-non-functional-requirements)
8. [Open Questions](#8-open-questions)
- [Appendix A — File Analysis Log](#appendix-a--file-analysis-log)
- [Appendix B — Assumptions](#appendix-b--assumptions)
- [Appendix C — Configuration Registry](#appendix-c--configuration-registry)

---

## 1. Glossary

> Every domain noun, status value, enum constant, product type, role,
> external system name, payment mode, and business abbreviation that
> appears anywhere in this document must be defined here.
> Include numeric codes where applicable (e.g., "Daily(1), Weekly(2)").
> Minimum: one entry per domain noun used in Sections 2–6.

| Term | Definition |
|------|-----------|
| **[Term]** | [Complete business definition. Include all sub-values and numeric codes if applicable.] |

---

## 2. Domain Model

> All properties extracted directly from source. Field names preserved.
> Types shown as in code. Business meaning, constraints, and relationships
> are captured in the Description column.

---

### 2.1 Aggregate Roots

---

#### 2.1.[n] [AggregateName]

Identified by `[idType]` (assigned at creation). [Narrative: what it
represents, what it owns, its key relationships to other aggregates.]

| Property | Type | Description |
|----------|------|-------------|
| **[Group Header e.g. Identifiers]** | | |
| [fieldName] | `[type]` | [Business meaning. Required / Optional. Constraints. Default if any.] |
| **[Group Header e.g. Financial Amounts]** | | |
| [fieldName] | `[type]` | [description] |
| **[Group Header e.g. Status & Flags]** | | |
| [fieldName] | `[statusType]` | [All permitted values. Lifecycle governed by Section 2.5.] |
| **[Group Header e.g. Configuration References]** | | |
| [fieldName] | `[RefType]` | [What this references and its business semantics.] |
| **Ownership** | | |
| [fieldName] | `[OwnerType]` | [Owning entity and foreign key relationship.] |
| **Child Collections** | | |
| [fieldName] | `List<[ChildType]>` | [What this collection holds. Sort order if defined.] |
| **Audit** | | |
| createdBy | `Long` | User identifier of the creator. |
| dateCreated | `Date` | Auto-set on creation. Not editable. |
| updatedBy | `Long` | User identifier of the last modifier. |
| lastUpdated | `Date` | Auto-updated on each change. Not editable. |

> ⚠️ Verify row count matches field count in source before proceeding.

> Repeat 2.1.n for every Aggregate Root.

---

### 2.2 Entities

---

#### 2.2.[n] [EntityName]

Belongs to [AggregateName] (via [field] foreign key). [One sentence.]

| Property | Type | Description |
|----------|------|-------------|
| [fieldName] | `[type]` | [description] |
| **Audit** | | |
| createdBy / updatedBy | `Long` | User identifiers. |
| dateCreated / lastUpdated | `Date` | Auto-managed timestamps. |

> Repeat 2.2.n for every Entity.

---

### 2.3 Value Objects

> Immutable objects with no identity. Listed as bullets.
> Include ALL enum constants with numeric codes where applicable.

- **[ValueObjectName]** — [Definition. All values: VALUE_A(1), VALUE_B(2), VALUE_C(3).]
- **[AnotherVO]** — [Description.]

---

### 2.4 Domain Events (Event Sourcing Stream)

> Immutable records of state changes. Payloads persist in the event stream.

| Event Name | Triggered By | Aggregate | Marks Transition |
|-----------|-------------|-----------|-----------------|
| [EventName] | [CommandName] command | [Aggregate] | [STATE_A → STATE_B] |
| [EventName] | [CommandName] command | [Aggregate] | (new aggregate created) |

**[EventName] payload:**

| Property | Type | Description |
|----------|------|-------------|
| [aggregateId] | `[type]` | Identifies which [Aggregate] instance this event records. |
| [actorId] | `[type]` | Identifies who triggered this event. |
| [changedField] | `[type]` | New value after state change. |
| occurredAt | `Date` | When the event occurred. Set by the system. Immutable. |
| eventVersion | `int` | Schema version for forward compatibility. |

> Repeat for every Domain Event.

---

### 2.5 State Lifecycles

> Must account for every enum value. Show terminal states.
> Show forbidden transitions explicitly.

**[AggregateName]:**
```
[STATE_A] ──[trigger]──► [STATE_B] ──[trigger]──► [STATE_C]
         └──[trigger]──► [STATE_D]  (terminal)
[STATE_B] ──[trigger]──► [STATE_D]

Forbidden: [STATE_C] → any  (terminal — no further transitions)
           [STATE_B] → [STATE_A]  (reversal not permitted)
```

---

### 2.6 Read Models (Query Projections)

> Read Models are purpose-built views returned by QUERY operations.
> Where the source returned domain objects directly, document only the
> serialised fields and add a DDD note to implement as a dedicated Projection.

---

#### 2.6.[n] [ReadModelName]

**Used by**: [Q-nn — QueryName]
**DDD note**: [Dedicated DTO in source | Derived from domain object — implement
               as a separate Read Model / Projection class in the new system]

| Property | Type | Description |
|----------|------|-------------|
| [fieldName] | `[type]` | [Business meaning. Derived from: [source field or calculation].] |
| **Pagination Envelope** | | |
| pageNumber | `int` | Current page number (zero-based). |
| pageSize | `int` | Number of items per page. |
| totalElements | `long` | Total matching records across all pages. |

**Filtering Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|---------|-------------|
| [filterParam] | `[type]` | Yes / No | [What it filters. Default value if any.] |

**Sorting:**
- Default sort: [field] [direction]
- Sortable fields: [list]

> Repeat 2.6.n for every QUERY operation.

---

## 3. Business Calculations

> All formulas extracted from service classes. Each must be implemented exactly.
> Where alternatives exist (e.g., flat rate vs. reducing balance), document both
> with their selection condition.

---

### 3.[n] [Calculation Name]

**Purpose**: [One sentence — what this calculates and when it is used.]

**Inputs:**

| Input | Business Type | Description |
|-------|--------------|-------------|
| [param] | [type] | [meaning] |

**Output:** [Business Type] — [meaning of the result]

**Formula:**

```
[Express as a clean mathematical formula or numbered algorithm steps]

Example:
  installmentAmount = (principal + totalInterest) / numberOfInstallments

  Where:
    totalInterest = principal × annualInterestRate × (durationMonths / 12)

  Alternative (Reducing Balance Method):
    Use standard amortisation formula:
    installmentAmount = principal × r × (1 + r)^n / ((1 + r)^n - 1)
    Where r = monthlyInterestRate, n = numberOfInstallments
```

**Applies when:** [Condition that selects this formula over alternatives]

**Edge cases:**

| Condition | Expected behaviour |
|-----------|-------------------|
| [e.g., duration = 0] | [what should happen] |
| [e.g., amount = 0] | [what should happen] |

> Repeat 3.n for every extracted calculation formula.

---

## 4. CQRS Map

| Ref | Operation Name | Type | Aggregate | Actor | Read Model | Produces Event |
|-----|---------------|------|-----------|-------|------------|---------------|
| C-01 | [CommandName] | COMMAND | [Aggregate] | [Actor] | — | [EventName] |
| Q-01 | [QueryName] | QUERY | [Aggregate] | [Actor] | [ReadModelName] | — |

---

## 5. Functional Requirements

> EARS Templates:
> UBIQUITOUS   : The system shall [action].
> EVENT-DRIVEN : WHEN [trigger], the system shall [response].
> UNWANTED     : IF [condition], THEN the system shall [response].
> OPTIONAL     : WHERE [feature/permission], the system shall [capability].
> COMPLEX      : WHERE [condition], WHEN [trigger], IF [guard], THEN the system shall [response].

---

### 5.[n]. [Feature Group Name]

---

#### UC-[nn]: [Use Case Title]

> **CQRS Ref**     : [C-nn or Q-nn]
> **Type**         : COMMAND | QUERY
> **Actor**        : [who initiates]
> **Preconditions**: [summary — full list in Orchestration Steps below]
> **Domain Event** : [EventName(s)] | N/A
> **Read Model**   : [ReadModelName] | N/A

---

##### Happy Path

WHEN [Actor] submits a valid [operation] request
  [description of the request],
  the system shall [action 1],
  [action 2, ordered],
  [action 3],
  and return [the result / Read Model].

WHEN the [Aggregate] is successfully [mutated],
  the system shall publish a [EventName] event to the domain event stream.

---

##### Input Validation

> One IF/THEN per validation rule — required fields, format constraints, conditional requirements.

IF [field] is absent or empty,
  THEN the system shall reject the request
  and return a validation error identifying the missing [field].

IF [field] does not conform to [rule in business language],
  THEN the system shall reject the request
  and return a validation error for that field.

IF the mode of payment is [Mode] and [conditional field] is missing,
  THEN the system shall reject the request
  and return a validation error for the missing [conditional field].

IF a [Aggregate] with the same [unique field] already exists [within scope],
  THEN the system shall reject the request
  and inform the caller that the [field] must be unique.

---

##### Business Rules

> One IF/THEN or WHERE/IF/THEN per rule. Every precondition from Step 4e must appear. Do not group rules.

IF the [Aggregate] does not exist for the given identifier,
  THEN the system shall reject the request
  and inform the caller that the [Aggregate] was not found.

IF the [Aggregate] is not in [required state],
  THEN the system shall reject the request
  and inform the caller of the current state and the required state.

WHERE [product type / project config / feature flag] [condition],
  IF [guard],
    THEN the system shall reject the request
    and inform the caller that [reason].

---

##### [Domain-Specific] Business Rules

> Use named sub-sections for distinct rule clusters (e.g., "Insurance Rules", "Exposure Limit Rules").

WHERE [specific feature area] is configured for [entity],

  IF [condition within that area],
    THEN the system shall reject the request
    and inform the caller that [reason].

---

##### Authorization

WHERE the caller does not hold an authenticated session,
  the system shall deny the request
  and return an authentication failure.

WHERE the caller's accessible [offices / projects] do not include
  the [Aggregate]'s [office / project],
  the system shall deny the request
  and return an authorisation failure without disclosing resource details.

---

##### Orchestration Steps  *(COMMAND use cases only)*

> Documents the execution sequence, transaction boundary, and
> compensating actions. Essential for Saga / Process Manager implementation.

| Step | Action | In Transaction? | Compensating Action on Failure |
|------|--------|----------------|-------------------------------|
| 1 | Validate all preconditions | Yes | — (nothing to undo) |
| 2 | [Create / mutate Aggregate] | Yes | [Undo Step 2 action] |
| 3 | [Transition state of related Aggregate] | Yes | [Revert to prior state] |
| 4 | [Update related entity] | Yes | [Revert update] |
| 5 | [Record transaction / audit entry] | Yes | — (atomic boundary ends here) |
| 6 | [Publish Domain Event] | No (async) | Retry until acknowledged |
| 7 | [Generate voucher / send notification] | No (async) | Log failure; do not fail command |

**Transaction boundary**: Steps [N] through [M] are executed atomically.
Failure at any step within the boundary rolls back all prior steps in
the boundary and the entire command is rejected with a specific error.

**Async steps**: Steps [N+] are fire-and-forget. Failure does not fail
the command but must be retried via the event stream.

---

##### Edge Cases and Corner Cases

IF [amount submitted] [exceeds / differs from] [reference amount],
  THEN the system shall [adjust and recalculate accordingly],
  and proceed with the adjusted values.

IF two concurrent requests target the same [Aggregate],
  THEN the system shall detect the conflict via the version counter,
  reject the later request,
  and advise the caller to retry with the latest version.

IF [idempotency — same request received again],
  THEN the system shall return the result of the original request
  without creating duplicate records or publishing duplicate events.

---

##### Side Effects

WHEN [EventName] is published,
  the system shall asynchronously [side effect]
  without blocking the caller response.

WHEN [EventName] is published,
  the system shall [synchronously] record [transaction / history entry]
  capturing [the relevant fields].

WHERE [product / feature] is active and [condition],
  the system shall [conditional side effect].

---

##### Response Shape  *(QUERY use cases only)*

The system shall return the [ReadModelName] read model
  as defined in Section 2.6.[n].

WHERE no records match the filter criteria,
  the system shall return an empty result set
  and not treat this as an error condition.

---

#### UC-[nn+1]: [Use Case built on top of UC-nn]

> **CQRS Ref** : [C/Q-nn]
> **Type**     : COMMAND | QUERY
> **Actor**    : [Actor]
> **Domain Event** : [EventName]

---

##### Happy Path

[EARS statements specific to this UC]

---

##### Business Rules (in addition to UC-[nn] rules)

> List ONLY rules that are additional or different from the base UC.
> Do not repeat shared rules. State which UC is the base.

IF [additional condition specific to this UC],
  THEN the system shall reject the request
  and inform the caller that [reason].

---

##### Side Effects (in addition to UC-[nn] side effects)

WHEN [event] is published,
  the system shall [additional side effect unique to this UC].

---

[Repeat UC blocks for every entry in the CQRS Map]

---

## 6. Integration Contracts

> Documents every external system this bounded context communicates with.
> Essential for implementing adapters and anti-corruption layers in the
> new system.

---

### 6.[n] [External System Name]

**Direction**: Outbound | Inbound | Bidirectional
**Protocol**: REST / SOAP / Messaging / Database / File
**Purpose**: [One sentence — what business function this integration enables]

**Operations:**

| Operation | Trigger | Request Data | Response Data | On Failure |
|-----------|---------|-------------|---------------|-----------|
| [operationName in business terms] | [When it is called] | [What is sent] | [What is returned] | [Business consequence] |

**Failure handling:**
- Synchronous failure: [how the calling use case responds]
- Timeout: [behaviour]
- Retry policy: [if applicable]

> Repeat 6.n for every external system found.

---

## 7. Non-Functional Requirements

### 7.1 Permission Matrix

> Office Filter = Yes means scoped to the user's accessible offices.
> Project Filter = Yes means scoped to the user's accessible projects.

| Operation | [ROLE_A] | [ROLE_B] | [ROLE_C] | Office Filter | Project Filter |
|-----------|---------|---------|---------|--------------|--------------|
| [CommandName] | ✓ | ✗ | ✗ | Yes | Yes |
| [QueryName] | ✓ | ✓ | ✓ | Yes | Yes |

### 7.2 Consistency Model

Strong consistency within a single Aggregate boundary. At-least-once delivery with eventual consistency for Domain Events to downstream subscribers.

### 7.3 Idempotency

All COMMAND operations are idempotent when the same idempotency key is presented within the defined time window. No duplicate Aggregates or Domain Events on replay.

### 7.4 Event Ordering

Domain Events for a single Aggregate are published and consumed in production order.

### 7.5 Concurrency Control

Optimistic concurrency using a version counter incremented on each mutation. Any mutation presenting a stale version number is rejected.

### 7.6 Audit Requirements

Immutable audit log of all COMMAND operations (actor, timestamp, aggregate identifier, command type, outcome), queryable by aggregate identifier for a minimum of [duration].

---

## 8. Open Questions

> Mandatory when: (A) a business rule could not be determined, (B) a class is [MISS],
> (C) a formula is partially extracted, (D) an integration contract is incomplete,
> (E) an Appendix B assumption has MEDIUM or LOW confidence.
> Every item must be resolved by a domain expert before implementation.

| Ref | Question | Triggered By | Impact if Unresolved |
|-----|---------|-------------|---------------------|
| OQ-01 | [Question] | [Source] | [Impact] |

---

## Appendix A — File Analysis Log

| File | Role | Key Rules / Data Extracted |
|------|------|--------------------------|
| [Name].[ext] | Controller | [N] endpoints; [N] COMMANDS, [N] QUERIES |
| [Name].[ext] | COMMAND service | [N] preconditions; [N] calc calls; [N] ext calls |
| [Name].[ext] | Aggregate Root | [N] fields; [N] unique constraints |
| [Name].[ext] | Service | [N] calculation formulas |
| [Name].[ext] | External Client | [N] integration points |
| [Name].[ext] | Constants | [N] status/type codes |

---

## Appendix B — Assumptions

> MEDIUM or LOW confidence entries must have a matching OQ in Section 8.

| Ref | Assumption | Based On | Confidence |
|-----|-----------|---------|-----------|
| A-01 | [Inferred rule in business language] | [Code pattern] | HIGH / MEDIUM / LOW |

---

## Appendix C — Configuration Registry

> All configuration flags discovered that drive conditional business behaviour.
> The new system must implement these as configurable settings, not hardcoded
> conditions.

| Config Entity | Flag / Field | Type | Effect When Enabled | Effect When Disabled | Default |
|--------------|-------------|------|--------------------|--------------------|---------|
| [PolicyEntity] | [flagName] | `boolean` | [Business effect when true] | [Business effect when false] | [true/false/unknown] |
```

---

## STEP 6 — Quality Gate

Run every check before saving. Failed checks require revision.

### Domain Model Completeness
```
□ Every [READ] domain class has a property table in 2.1 or 2.2.
□ Field count verified against source class — count mismatches are defects.
□ Every [READ] enum has a 2.3 bullet with ALL values and numeric codes.
□ Every [READ] event class has a payload table in 2.4.
□ State lifecycle in 2.5 accounts for ALL enum values — none omitted.
□ Every QUERY has a Read Model in 2.6 with response fields, filters, sort.
□ Read Models sourced from domain objects carry the DDD best-practice note.
□ Audit fields documented as auto-managed and absent from command inputs.
□ Bold grouping rows used for all aggregates with more than 10 fields.
```

### Business Calculations Completeness
```
□ Every calculation method found in loaded service files has a block in Section 3.
□ Each formula block has: purpose, inputs table, output, formula, applies-when,
  edge cases table.
□ Alternative formulas (e.g., flat rate vs. RBM) documented in the same block
  with their selection conditions.
□ No formula is described as "the system shall calculate" without the actual
  formula being specified.
```

### Unique Constraint → EARS Coverage
```
□ Every unique constraint extracted in Step 3d-2 has a corresponding
  IF/THEN EARS statement in Section 5 of the relevant UC.
□ Scope of uniqueness stated (system-wide vs. per parent entity).
```

### Custom Validator → EARS Coverage (Grails)
```
□ Every custom validator closure extracted in Step 3d-3 has been translated
  into one or more IF/THEN EARS statements.
□ No validator logic has been silently discarded.
```

### Functional Requirements Completeness
```
□ Every CQRS Map entry (Section 4) has a matching UC in Section 5.
□ Every precondition in the Step 4e registry appears as an EARS statement.
□ Every COMMAND UC has an Orchestration Steps table with:
    - transaction boundary clearly marked
    - compensating action per in-transaction step
    - async steps identified as non-blocking
□ Domain-specific rule clusters have their own named sub-sections.
□ "In addition to UC-nn" used where a UC inherits base rules.
□ Every QUERY UC has a Response Shape sub-section.
□ Every async side effect stated as non-blocking.
```

### Integration Contracts Completeness
```
□ Every external call found in Step 3d-5 has an entry in Section 6.
□ Each entry documents: direction, protocol, trigger, request data,
  response data, and on-failure behaviour.
□ [MISS] integration clients have OQ entries in Section 8.
```

### Glossary and Configuration
```
□ Every domain noun in Sections 2–6 is defined in Section 1.
□ Numeric codes included in relevant Glossary entries.
□ Every config flag from Step 3d-7 has an entry in Appendix C.
□ TOC is present and section references are accurate.
```

### Zero-Code-Reference Check
```
□ No framework annotations in EARS statements.
□ No method names in EARS statements.
□ No table/column names in EARS statements.
□ HTTP status codes replaced with business language.
□ Exception class names replaced with business failure descriptions.
□ Property names and types in Section 2 tables are the only exception.
```

### Permission Matrix
```
□ Section 7.1 has one row per operation × role combination.
□ Office filter and project filter columns are populated.
□ Every role name used in Section 7.1 is defined in the Glossary.
```

### Open Questions
```
□ Section 8 populated for every [MISS], every MEDIUM/LOW assumption,
  every partially-extracted formula, every unknown integration contract.
□ Each OQ states the impact of leaving it unresolved.
```

---

## STEP 7 — Output Confirmation

```
✅ EARS document generated:
   📄 docs/ears/<BoundedContextName>-EARS.md

   Summary
   ─────────────────────────────────────────────────────────────
   Bounded Context      : <name>
   Files loaded         : <count>
     Controllers        : N
     Services / Actions : N
     Aggregates         : N  (total fields: N)
     Entities           : N  (total fields: N)
     Value Objects/Enums: N  (total values: N)
     Events             : N
     Commands / DTOs    : N
     External Clients   : N
     Config/Policy      : N
     Constants          : N
   Files not found      : N
   ─────────────────────────────────────────────────────────────
   Glossary terms       : N
   Read Models          : N  (total fields: N)
   Business Calculations: N  (total formulas: N)
   Use Cases            : N  (Commands: N · Queries: N)
   EARS statements      : ~N
   Integration contracts: N  (operations: N)
   Config flags         : N
   Unique constraints   : N  (→ N EARS statements)
   Custom validators    : N  (→ N EARS statements)  [Grails only]
   Assumptions          : N
   Open Questions       : N
   ─────────────────────────────────────────────────────────────

   ⚠️  Open Questions requiring domain expert resolution:
   [OQ-01] <summary>
   [OQ-02] <summary>
```

---

## Common Failure Modes

| Failure | Symptom | Prevention |
|---------|---------|-----------|
| **Missing fields** | Aggregate table has 15 rows; source has 70 | Count fields before and after — mismatch = defect |
| **Missing formulas** | "The system shall calculate X" with no formula | Every calculation method → Section 3 block |
| **Missing read model** | Query has no response shape | Every QUERY → 2.6 entry + Response Shape sub-section |
| **Missing orchestration** | COMMAND has no step sequence | Every COMMAND → Orchestration Steps table |
| **Validator rules dropped** | Grails custom validators not translated | Step 3d-3 mandatory for every Grails domain class |
| **Unique constraints as only DB rules** | No EARS statement for duplicate | Step 3d-2 → IF/THEN statement for every unique constraint |
| **Integration gaps** | External calls not in Section 6 | Step 3d-5 + Section 6 check in Quality Gate |
| **Missing config flags** | WHERE conditions with no Appendix C entry | Step 3d-7 → Appendix C row for every boolean flag |
| **Collapsed rule groups** | Insurance/mobile money merged into generic rules | Each distinct rule cluster → its own named sub-section |
| **Duplicated base rules** | UC-02 repeats all 19 rules from UC-01 | "In addition to UC-nn" pattern — list only additions |
| **No permission matrix** | Auth scattered only in UC blocks | Step 4k → Section 7.1 matrix |
| **Thin glossary** | Terms undefined in Section 1 | Collect every domain noun before writing Section 1 |
| **Tech leakage** | @Transactional, findById in EARS statements | Zero-code-reference check in Step 6 |
| **Persona drift** | HOW instead of WHAT in requirements | Re-read persona anchor before each UC |
| **Missing OQ** | Inferred rules with no question raised | Every Appendix B entry → at least one OQ |