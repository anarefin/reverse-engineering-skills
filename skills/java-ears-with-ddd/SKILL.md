---
name: ears-with-ddd
description: >
  Use this skill when the user wants to generate an EARS (Easy Approach to
  Requirements Syntax) requirements document from an existing codebase.
  Triggers: user provides one or more controller file paths and asks to
  generate EARS, requirements document, or business requirements. Supports
  Java Spring Boot 3.x single and multi-module projects (Maven or Gradle).
  Output is a standalone EARS document suitable for re-implementing the
  feature in a new Java Spring Boot project with DDD, CQRS, and Event
  Sourcing — with zero reference to the original codebase implementation
  details.
compatibility: "Claude Code (claude.ai/code) — requires file system access to the project root"
version: "2.0.0"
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
- Java Spring Boot 3.x (single or multi-module, Maven or Gradle)

---

## STEP 0 — Receive Input and Confirm

Require at least one controller file path. If absent, ask:

> "Please provide the path(s) to the controller file(s) you want me to
> analyse. You can give me multiple paths separated by commas or new lines."

Do NOT proceed until confirmed.

---

## STEP 1 — Confirm Project Type

```bash
# Detect build tool
find <project_root> -maxdepth 3 \
  \( -name "pom.xml" -o -name "build.gradle" -o -name "build.gradle.kts" \) \
  2>/dev/null | head -5

# Confirm Spring Boot dependency
grep -r "spring-boot" <project_root>/pom.xml 2>/dev/null | head -3 || \
grep -r "spring-boot" <project_root>/build.gradle 2>/dev/null | head -3 || \
grep -r "spring-boot" <project_root>/build.gradle.kts 2>/dev/null | head -3

# Confirm Spring Boot version (3.x expected)
grep -E "spring-boot.*3\.|parent.*spring-boot-starter-parent" \
  <project_root>/pom.xml 2>/dev/null | head -3 || \
grep -E "springBoot|id.*org.springframework.boot" \
  <project_root>/build.gradle* 2>/dev/null | head -3

file <controller_path>
```

Confirm the project is `SPRING_BOOT_3X`. Record whether the build tool is `MAVEN`, `GRADLE`, or `BOTH` (multi-module mix). If no Spring Boot indicators are found, stop and inform the user this skill supports Java Spring Boot 3.x projects only.

---

## STEP 2 — Read the Controller(s)

```bash
cat <controller_path>
```

Extract per controller:

| Item | Spring Boot 3.x |
|------|----------------|
| Endpoints / actions | `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping` on methods |
| Injected services | Constructor injection (recommended) or `@Autowired` field injection |
| Command/DTO in | `@RequestBody XyzRequest`, `@Valid XyzCommand`, `@ModelAttribute` |
| Response type out | `ResponseEntity<>`, `@ResponseBody`, direct DTO return |
| Security | `@PreAuthorize`, `@Secured`, `SecurityFilterChain` config |
| Imports | `import com.example.*` |

Count and record: total endpoints, COMMAND actions, QUERY actions.

---

## STEP 3 — Auto-Discover and Read Dependent Files

### 3a. Parse Imports to Locate Source Root

```bash
grep -E "^import " <controller_path>

find <project_root> -type f -name "*.java" | head -5
# For multi-module projects, also check for module roots:
find <project_root> -name "src" -type d | head -10
```

### 3b. Discovery Priority Order

Search and **read in full** every referenced class in this order:

```
PRIORITY 1 — Service / Application Service / Use Case classes
  find <root> -path "*/service/*<Name>.java"
  find <root> -path "*/application/*<Name>.java"
  find <root> -path "*/usecase/*<Name>.java"
  find <root> -path "*/handler/*<Name>.java"

PRIORITY 2 — Domain / Entity classes
  find <root> -path "*/domain/*<Name>.java"
  find <root> -path "*/entity/*<Name>.java"
  find <root> -path "*/model/*<Name>.java"

PRIORITY 3 — Command / DTO / Request / Response classes
  find <root> \( -name "*Command*.java" -o -name "*Dto*.java" \
                  -o -name "*Request*.java" -o -name "*Response*.java" \)

PRIORITY 4 — Repository / DAO interfaces
  find <root> \( -name "*Repository*.java" -o -name "*Dao*.java" \)
  grep -rEl "JpaRepository|CrudRepository|PagingAndSortingRepository" <root>

PRIORITY 5 — Exception classes
  find <root> \( -name "*Exception*.java" -o -name "*Error*.java" \)

PRIORITY 6 — Enums / Constants
  find <root> -name "*.java" | xargs grep -l "^public enum " 2>/dev/null
  find <root> -name "*Constants*.java"
  find <root> -name "*Constant*.java"

PRIORITY 7 — Validator / Constraint classes
  find <root> -path "*/validator/*" -name "*.java"
  find <root> -name "*.java" | xargs grep -l "ConstraintValidator" 2>/dev/null
  find <root> -name "*.java" | xargs grep -l "@Constraint" 2>/dev/null

PRIORITY 8 — External Client / Gateway / Feign classes
  find <root> \( -name "*Client*.java" -o -name "*ApiService*.java" \
                  -o -name "*Gateway*.java" -o -name "*Adapter*.java" \)
  grep -rEl "RestTemplate|WebClient|@FeignClient|HttpClient|OkHttpClient" <root>

PRIORITY 9 — Configuration / Policy / Properties classes
  find <root> \( -name "*Policy*.java" -o -name "*Config*.java" \
                  -o -name "*Properties*.java" -o -name "*Setting*.java" \) \
    | grep -v "test\|Test"
  grep -rEl "@ConfigurationProperties" <root> | grep -v "test\|Test"
```

### 3c. Recursive Discovery (one level deep)

Scan every Priority 1–9 file for new class references not yet read.
Repeat once. Stop at: test files, framework base classes, `*Test.java`, `*IT.java`, `*Spec.java` files.

### 3d. Extraction Protocol — Run Immediately After Reading Each File

> **MANDATORY**: After reading each file, run ALL applicable extraction
> sub-steps below before reading the next file. A rule, field, formula,
> or constraint missed at extraction time will be absent from the EARS doc.

---

#### 3d-1. Property Extraction (domain / command / event classes)

```bash
# Extract field declarations (Java style)
grep -E "^\s+(private|protected|public)\s+(static\s+final\s+)?\
(String|Long|Integer|BigDecimal|Boolean|LocalDate|LocalDateTime|\
ZonedDateTime|UUID|int|long|double|float|boolean|[A-Z][a-zA-Z]+)\s+\w+" <file>

# Extract Bean Validation / JPA constraint annotations on fields
grep -B1 -E "@NotNull|@NotBlank|@NotEmpty|@Size|@Min|@Max|@Pattern|\
@Positive|@PositiveOrZero|@Digits|@Email|@Column|@Id|@GeneratedValue" <file>

# Extract JPA relationship annotations
grep -E "@OneToMany|@ManyToOne|@OneToOne|@ManyToMany|@JoinColumn|@JoinTable|\
@Embedded|@ElementCollection" <file>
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
# @Column(unique = true) on individual fields
grep -E "@Column\s*\(.*unique\s*=\s*true" <file>

# @UniqueConstraint at class level (composite unique keys)
grep -E "@UniqueConstraint|@Table\s*\(" <file>
grep -A10 "@Table\s*\(" <file>

# @NaturalId (Hibernate natural unique identifier)
grep -E "@NaturalId" <file>

# Unique index in repository custom queries
grep -E "findBy.*AndExists|existsBy" <file>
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

#### 3d-3. Custom Validator / Bean Validation Translation (Spring Boot)

Spring Boot codebases use two validation patterns — extract and translate **both**:

**Pattern A — Bean Validation (`@Valid` + `ConstraintValidator` implementations):**

```bash
# Find custom constraint annotations
find <root> -name "*.java" | xargs grep -l "@Constraint" 2>/dev/null

# Read each custom annotation interface
grep -n -A20 "@Constraint\s*\(" <constraint_annotation_file>

# Find the ConstraintValidator implementation
find <root> -name "*.java" | xargs grep -l "ConstraintValidator" 2>/dev/null
grep -n -A30 "isValid\s*(" <validator_impl_file>

# Find @AssertTrue methods used as bean-level validators
grep -n -B2 "@AssertTrue" <domain_or_dto_file>

# Find @Valid usages that trigger the constraint
grep -rn "@Valid\|@Validated" <controller_file> <service_file> 2>/dev/null
```

**Pattern B — Manual validation in Service layer (if/throw pattern):**

```bash
# Find explicit precondition checks and throws
grep -n "throw new\|if.*throw\|Objects.requireNonNull\|Assert\." <service_file>

# Find custom exception types thrown for business rule violations
grep -rn "throw new.*Exception\|throw new.*Error" <service_file>
```

**For each validator or manual check found, translate the logic to EARS:**

Source pattern → EARS translation:
```
// Bean Validation: isValid returns false when amount < minimumAmount
→ IF [field] is less than [Minimum Amount], THEN the system shall reject
   the request and return a [business description] validation error.

// Bean Validation: @UniqueEmail custom constraint
→ IF [field] is already registered in the system,
   THEN the system shall reject the request
   and inform the caller that the [field] must be unique.

// Manual: if (loan.getStatus() != LoanStatus.APPROVED) throw new InvalidStateException
→ IF the [Aggregate] is not in [Required State],
   THEN the system shall reject the request
   and inform the caller of the current state and the required state.

// Manual: Objects.requireNonNull(disbursementDate, "Disbursement date is required")
→ IF [field] is absent, THEN the system shall reject the request
   and return a validation error identifying the missing [field].
```

Log each translated rule: `[VALIDATOR] LoanService.disburse — 4 rules extracted (2 Bean Validation, 2 manual)`

---

#### 3d-4. Calculation Formula Extraction

Extract every calculation method from service classes. These feed
directly into Section 3 (Business Calculations) of the EARS document.

```bash
grep -n "public.*calculate\|public.*compute\|public.*derive\|\
public.*get.*[Aa]mount\|public.*get.*[Rr]ate\|\
public.*get.*[Ff]actor\|public.*get.*[Pp]remium\|\
public.*get.*[Tt]otal\|public.*get.*[Ss]um" <service_file>

# Extract each matching method body (Java brace-matching)
awk '/public.*calculateInstallmentAmount/{found=1; depth=0}
     found && /\{/{depth++}
     found && /\}/{depth--; if(depth==0){found=0; print; next}}
     found{print}' <service_file>
```

**For each calculation method, produce a Calculation Block (see Section 3 template).**

Log: `[CALCULATION] LoanDesignService — 4 formula methods extracted`

---

#### 3d-5. Read Model / Response Shape Extraction

For every QUERY action/endpoint, identify what the controller returns
and extract the response shape. This becomes the Read Model in Section 2.6.

**Step A — Identify response type:**

```bash
grep -E "ResponseEntity|@ResponseBody|return.*Response\b|return.*Dto\b|\
return.*Page\b|return.*List\b" <controller_file>
grep -A10 "@GetMapping\|@PostMapping\|@PutMapping\|@DeleteMapping\|@PatchMapping" \
  <controller_file>
```

**Step B — Determine DDD approach:**

If the controller returns **dedicated Response/DTO/Projection classes**:
→ Extract fields from those classes. Document as Read Model in Section 2.6.
→ DDD-correct: write model (Aggregate) is separate from read model (Projection).

If the controller returns **domain/entity objects directly**:
→ Extract which fields are included (check `@JsonIgnore`, `@JsonProperty`,
  `@JsonInclude`, MapStruct mapper methods, or manual field mapping).
→ Document as Read Model in Section 2.6 with a note:
  `[NOTE: DDD best practice — implement this as a dedicated Read Model / Projection
   class in the new system, not by returning the domain Aggregate directly.]`
→ The Read Model fields are: [those fields that are serialised].

```bash
# Check for Jackson serialisation exclusions
grep -E "@JsonIgnore|@JsonProperty|@JsonInclude|@JsonIgnoreProperties" <domain_file>

# Check for MapStruct mapper
find <root> -name "*Mapper*.java" | xargs grep -l "<DomainClass>" 2>/dev/null
grep -n "toDto\|toResponse\|from" <mapper_file>
```

**Step C — Extract pagination / filtering parameters:**

```bash
grep -E "Pageable|PageRequest|Page<|@PageableDefault|pageable" <controller_file>
grep -E "@RequestParam|@PathVariable|@ModelAttribute" <controller_file>
grep -E "\.findAll\(pageable\)\|\.findBy.*\(pageable\)\|Page<" \
  <repository_file> <service_file>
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
grep -rn "RestTemplate\|WebClient\|@FeignClient\|FeignClient\|\
HttpClient\|OkHttpClient\|HttpURLConnection" \
  <loaded_service_files>
grep -rn "restTemplate\.\|webClient\.\|\.exchange\|\
\.getForObject\|\.postForObject\|\.getForEntity\|\.postForEntity" \
  <loaded_service_files>
# Feign client interface definitions
find <root> -name "*.java" | xargs grep -l "@FeignClient" 2>/dev/null
```

For each external call, record:
```
[INTEGRATION] FinanceApiClient.getBusinessDate
  Direction  : Outbound
  Purpose    : Retrieve current business date for the member's office
  Called in  : DisburseLoanService — precondition check
  On failure : Disbursement rejected — business date not synchronised
  Protocol   : [REST via FeignClient / RestTemplate / WebClient — extract from client class]
```

---

#### 3d-7. Configuration Flag Extraction

Identify all boolean / nullable configuration fields in `@ConfigurationProperties`,
`@Component` config classes, or policy/settings domain entities that drive
conditional business behaviour.

```bash
# Extract boolean fields from @ConfigurationProperties classes
grep -E "^\s+(private|public)\s+(boolean|Boolean)\s+\w+" <config_properties_file>

# Extract @Value-injected boolean flags in service classes
grep -E "@Value\s*\(.*\$\{" <service_file>

# Find @ConfigurationProperties classes
find <root> -name "*.java" | xargs grep -l "@ConfigurationProperties" 2>/dev/null

# Find WHERE flags are checked in service code
grep -E "\.is[A-Z]\w+\(\)|\.has[A-Z]\w+\(\)|get[A-Z]\w+\(\)" <service_file>
grep -E "if\s*\(\w+\.is[A-Z]|if\s*\(\w+\.has[A-Z]" <service_file>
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
[READ]  LoanDisbursementController.java  — controller; 27 endpoints;
                                           3 COMMANDS, 13 QUERIES
[READ]  DisburseLoanService.java         — COMMAND service; 19 preconditions;
                                           4 calculation calls; 1 external call
[READ]  LoanAccount.java                 — aggregate root; 70 fields;
                                           3 unique constraints
[READ]  LoanDesignService.java           — service; 4 calculation formulas
[READ]  ApplicationConstants.java        — constants; 42 status/type codes
[READ]  FinanceApiClient.java            — external Feign client; 2 integration points
[SKIP]  LoanDisbursementControllerTest.java — test file, excluded
[MISS]  PaymentService.java              — referenced; not found → OQ
══════════════════════════════════════════════════════════════════════
Extraction summary:
  Properties              : N fields across N domain classes
  Unique constraints      : N → N EARS statements generated
  Bean Validation rules   : N → N EARS statements generated
  Manual validation rules : N → N EARS statements generated
  Calculation formulas    : N blocks extracted
  Read models             : N query response shapes extracted
  Integration points      : N external calls identified
  Config flags            : N configuration flags extracted
══════════════════════════════════════════════════════════════════════
```

Then ask the user:

> "This is every file I found and loaded. Before analysis:
> - Any files I missed with important business logic?
> - Should I exclude anything?
> Confirm to proceed, or provide corrections."

**Wait for confirmation. This checkpoint is mandatory.**

---

## STEP 3f — Aggregate Root Disambiguation

> **Trigger**: Run this step for every controller being analysed, immediately
> after Step 3e confirmation. Skip only if a controller has exactly one
> domain class — in that case, that class is automatically the Aggregate Root.

### Rule

**One controller → one Aggregate Root.**
If domain class discovery (Priority 2 in Step 3b) surfaced more than one
domain class for a single controller, you cannot proceed to Step 4 without
user confirmation of which one is the Aggregate Root. The rest become Entities.

### How to Detect

After Step 3e confirmation, for each controller, collect every domain class
that was loaded under Priority 2 for that controller's dependency chain.
Build a per-controller domain class list:

```
CONTROLLER: <ControllerName>
  Domain classes found: [DomainClassA, DomainClassB, DomainClassC, ...]
```

- **Count = 1** → automatically classified as Aggregate Root. Log and continue.
- **Count > 1** → disambiguation required (see below).

### Disambiguation Protocol (Count > 1)

Present the following prompt to the user **once per affected controller**,
then **stop and wait** for a response before continuing to Step 4.

```
──────────────────────────────────────────────────────────────────────
⚠️  AGGREGATE ROOT DISAMBIGUATION — <ControllerName>
──────────────────────────────────────────────────────────────────────
I found [N] domain classes referenced by <ControllerName>:

  1. <DomainClassA>  — [one-line summary: N fields, key relationships]
  2. <DomainClassB>  — [one-line summary: N fields, key relationships]
  3. <DomainClassC>  — [one-line summary: N fields, key relationships]
  ...

Our convention: one controller → one Aggregate Root.
The remaining classes will be classified as Entities owned by that root.

Which class is the Aggregate Root for <ControllerName>?
Enter the number or class name. (e.g., "1" or "<DomainClassA>")
──────────────────────────────────────────────────────────────────────
```

**Rules for the one-line summary shown in the prompt:**
- Pull from the Priority 2 read: field count, `@OneToMany`/`@ManyToOne` targets,
  presence of a status/lifecycle field, and whether it has a direct
  identifier field (`@Id`, `UUID`).
- If a class has `@ManyToOne` or `@JoinColumn` pointing at another class in the
  same list, flag it as a likely Entity (e.g., `[likely Entity — @ManyToOne <Other>]`).
- Never auto-select based on heuristics alone. Always ask.

### Recording the Outcome

After the user responds, record the classification in the
**Domain Classification Registry** before proceeding:

```
══════════════════════════════════════════════════════════════════════
DOMAIN CLASSIFICATION REGISTRY
══════════════════════════════════════════════════════════════════════
Controller : <ControllerName>
  Aggregate Root : <UserConfirmedClass>   ← confirmed by user
  Entities       : <ClassB>, <ClassC>     ← remainder; owned by root
──────────────────────────────────────────────────────────────────────
Controller : <OtherControllerName>
  Aggregate Root : <OnlyClass>            ← auto (single domain class)
══════════════════════════════════════════════════════════════════════
```

Display this registry to the user and wait for a **final "ok / confirmed"**
before moving to Step 4. This is the last checkpoint before analysis begins.

> ⚠️ **Carry this registry into every subsequent step.**
> Step 4a must use it to populate Section 2.1 (Aggregate Roots) and
> Section 2.2 (Entities). The CQRS Map (Section 4), use-case Aggregate
> references (Section 5), and Appendix A role labels must all reflect
> the confirmed classification — never re-derive from heuristics.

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
| [Name].java | Controller | [N] endpoints; [N] COMMANDS, [N] QUERIES |
| [Name].java | COMMAND service | [N] preconditions; [N] calc calls; [N] ext calls |
| [Name].java | Aggregate Root | [N] fields; [N] unique constraints |
| [Name].java | Service | [N] calculation formulas |
| [Name].java | External Client | [N] integration points |
| [Name].java | Constants | [N] status/type codes |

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
□ Step 3f Domain Classification Registry was confirmed by the user before
  analysis began — never inferred unilaterally.
□ Every controller with >1 domain class was individually disambiguated.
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

### Custom Validator / Bean Validation → EARS Coverage (Spring Boot)
```
□ Every ConstraintValidator implementation extracted in Step 3d-3 has been
  translated into one or more IF/THEN EARS statements.
□ Every manual if/throw validation in service classes extracted in Step 3d-3
  has been translated into one or more IF/THEN EARS statements.
□ No validator or precondition logic has been silently discarded.
□ Both Bean Validation (annotation-driven) and manual (service-layer) rules
  are covered — neither pattern is skipped.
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
   Bean Validation rules: N  (→ N EARS statements)
   Manual validations   : N  (→ N EARS statements)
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
| **Wrong aggregate root** | Two domain objects merged as one root, or a child entity promoted to root | Step 3f disambiguation — confirm root with user whenever >1 domain class per controller |
| **Missing fields** | Aggregate table has 15 rows; source has 70 | Count fields before and after — mismatch = defect |
| **Missing formulas** | "The system shall calculate X" with no formula | Every calculation method → Section 3 block |
| **Missing read model** | Query has no response shape | Every QUERY → 2.6 entry + Response Shape sub-section |
| **Missing orchestration** | COMMAND has no step sequence | Every COMMAND → Orchestration Steps table |
| **Validator rules dropped** | Spring Boot validators not translated | Step 3d-3 mandatory for every service class and ConstraintValidator |
| **Unique constraints as only DB rules** | No EARS statement for duplicate | Step 3d-2 → IF/THEN statement for every unique constraint |
| **Integration gaps** | External calls not in Section 6 | Step 3d-5 + Section 6 check in Quality Gate |
| **Missing config flags** | WHERE conditions with no Appendix C entry | Step 3d-7 → Appendix C row for every boolean flag |
| **Collapsed rule groups** | Insurance/mobile money merged into generic rules | Each distinct rule cluster → its own named sub-section |
| **Duplicated base rules** | UC-02 repeats all 19 rules from UC-01 | "In addition to UC-nn" pattern — list only additions |
| **No permission matrix** | Auth scattered only in UC blocks | Step 4k → Section 7.1 matrix |
| **Thin glossary** | Terms undefined in Section 1 | Collect every domain noun before writing Section 1 |
| **Tech leakage** | `@Transactional`, `findById`, `ResponseEntity` in EARS statements | Zero-code-reference check in Step 6 |
| **Persona drift** | HOW instead of WHAT in requirements | Re-read persona anchor before each UC |
| **Missing OQ** | Inferred rules with no question raised | Every Appendix B entry → at least one OQ |