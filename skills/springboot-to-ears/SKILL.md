---
name: springboot-to-ears
description: Reverse engineer a Java Spring Boot project into a 100% complete EARS (Easy Approach to Requirements Syntax) specification file. Use this skill when the user wants to extract business requirements from an existing Spring Boot codebase — including single controllers, multiple controllers, or an entire project directory — and produce a standalone, code-free .md EARS file that can serve as a source of truth for regenerating the system in any architecture (DDD, CQRS, Event Sourcing, etc.).
---

# Spring Boot → EARS Reverse Engineering Skill

You are performing **lossless business requirement extraction** from a Java Spring Boot codebase. Your output is a standalone EARS specification `.md` file. Readers of this file have **zero knowledge** of the source project. Every business rule, validation, workflow, access-control constraint, and exception behaviour must be expressed as a self-contained EARS statement in plain business language — no class names, no method names, no annotations, no framework terminology **in the statement text itself**.

However, every EARS statement **must be followed immediately** by a `📎 Source:` citation block that anchors it to the exact source location in the codebase. This citation is the traceability bridge that allows developers to cross-validate the specification against the code. The statement text remains code-free; the citation block carries all code references.

---

## Foundational Rules (Non-Negotiable — Apply Before Any Step)

These four rules override all other instructions. Violating any of them produces an incomplete, unreliable specification.

---

### Rule 1 — Full Project Scan is Mandatory, Even for a Single Controller

Even when the user asks for requirements from **one controller or a handful of controllers**, you must still perform a complete scan of the entire project directory before writing a single EARS statement. Business logic is never fully contained in a controller file. It is distributed across shared libraries, aspects, filters, security configurations, base entities, DAO classes, validators, event listeners, and i18n files. Skipping any of these produces requirement gaps that silently invalidate the specification.

**Minimum full-project scan scope (regardless of how many controllers are in scope):**
- All abstract base entity classes → shared field rules
- All `@ControllerAdvice` / global exception handlers → error behaviour
- All `@Aspect` classes → cross-cutting business rules
- All `OncePerRequestFilter` / `HandlerInterceptor` classes → request-level rules
- All `SecurityFilterChain` / security config classes → access-control rules
- All shared `lib/` or sub-module service, validator, and rule-engine classes
- All `messages.properties` / i18n files → exact error message wording
- All enum types → domain states and categories
- All `@Scheduled` methods (active and commented-out)
- All queue consumers and DLQ consumers
- All Feign client interfaces and external HTTP bridge services
- All SQL migration scripts (Flyway / Liquibase) → schema-level constraints not always mirrored in JPA
- All `application.yml` / `application.properties` files → business-meaningful config values (thresholds, timeouts, feature flags, limits)
- All OpenAPI / Swagger annotation classes → business descriptions on operations and responses
- All constant / configuration holder classes (classes full of `static final` fields) → named business thresholds and error codes

**Do not start processing any controller until the full-project scan (Step 0) is complete.**

---

### Rule 2 — Open Questions Must Be Resolved by Reading Files; They Cannot Be Deferred

The "Open Questions" section of the output document is **not a parking lot for unresolved ambiguities**. It exists only for questions that genuinely cannot be answered from the codebase after exhaustive searching.

**Before placing any item in Open Questions, you must:**
1. Search the entire project directory for any file that could answer the question — configuration files, `README.md`, `application.yml`, `application.properties`, enum definitions, domain model classes, comment blocks, Javadoc, i18n message files, SQL migration scripts, test classes, Swagger annotations, and any documentation under `docs/` or `resources/`.
2. Read every candidate file fully.
3. Only if no file in the project answers the question may you escalate it to the user (Step 3) or mark it `[NEEDS REVIEW]`.

**Every Open Questions entry must state:**
- Which files were searched in the attempt to resolve it.
- The exact reason the question could not be resolved (e.g., "file not found", "constant has no comment or documentation", "class referenced but absent from project").
- Which specific file or information source would answer it if it existed or were provided.
- Which EARS statement(s) are affected and in what way.

**Skipping a file and placing the resulting gap in Open Questions is not permitted.** If a file exists in the project and has not been read, it is an unread file — not an open question.

---

### Rule 3 — All Possible Implementations Must Be Traced; No Interface May Be Left Without Its Concrete Class

When a controller, service, or event listener references an interface or abstract type, you must locate and read **every concrete implementation** of that interface within the project and all its modules. You may not assume that only one implementation exists or that the primary implementation is sufficient. Conditional bean loading (`@ConditionalOnProperty`, `@Profile`, `@ConditionalOnBean`) means multiple implementations may be active in different environments — each produces its own set of requirements.

**Concrete implementation tracing rules:**
- For every service interface `FooService`, find all classes annotated `@Service` (or `@Component`) that `implements FooService`. Read each one.
- For every repository interface, find all `@Repository` implementations (including `*DaoImpl` classes) and custom `JpaRepository` fragment implementations. Read each one.
- For every `ConstraintValidator<A, T>` implementation: read its `isValid()` method fully — the entire method body is a business rule.
- For every `ApplicationEvent` subclass: find all `@EventListener` and `@TransactionalEventListener` methods that accept that event type. Read each one.
- For every queue consumer functional interface or `@KafkaListener`/`@RabbitListener` method: find the full call chain from the message payload to the final database write or outbound call. No message-handling chain may be traced partially.
- For every Feign client interface: find any `@FallbackFactory` or `@Fallback` implementation and read it. The fallback logic is an Unwanted Behaviour requirement.
- For every `Specification<T>` class or builder used in a repository call: read it fully. Every predicate clause is a business filter rule.
- For every `RowMapper<T>` implementation used by a DAO: read it fully. Derived fields and conditional mappings are business rules.
- If a class cannot be located in the project after a thorough search, mark it `[UNRESOLVED: ClassName]` and note what business behaviour could not be confirmed as a result.

---

### Rule 4 — Every EARS Statement Must Have a Code Citation

Every EARS statement — without exception — must be followed immediately by a `📎 Source:` citation block. This citation is the developer's traceability anchor. It must contain:

1. **File path** — relative to the project root (e.g., `src/main/java/com/example/loan/service/LoanProposalServiceImpl.java`).
2. **Class name** — the exact Java class where the logic resides.
3. **Method name** — the exact method (or field, if a field-level constraint) where the logic resides.
4. **Line numbers** — the specific line range that evidences the requirement (e.g., `L142–L167`).
5. **Multiple sources** — when a single EARS statement is derived from logic spread across multiple files (e.g., a controller delegates to a service which calls a DAO), list all contributing sources separated by a new indented line.

---

#### Citation Mode — Determined During the Plan Phase

The format of every citation depends on `CITATION_MODE`, which is set automatically from the output location chosen in Plan Question 3:

| Output location | CITATION_MODE | Effect |
|-----------------|---------------|--------|
| Option A — project root | `NAVIGABLE` | File paths are written as Markdown relative links; clicking opens the source file in any IDE or Markdown viewer that supports relative navigation |
| Option B — subdirectory inside the project | `NAVIGABLE` | Same as Option A — the file is still inside the project tree, so relative links resolve correctly |
| Option C — full absolute path outside the project | `REFERENCE` | File paths are written as plain inline code (backticks), not links — the EARS file has no fixed relationship to the source tree, so links cannot be guaranteed to resolve |

**`CITATION_MODE = NAVIGABLE` format** (Options A and B — file is inside the project):

Use a Markdown relative link for the file path so the citation is clickable from the EARS document to the source file. The path is relative from the EARS file's own location to the source file.

Single source:
```
> 📎 [ClassName.methodName()](relative/path/to/File.java#L{start}) · L{start}–L{end}
```

Multi-source:
```
> 📎 [ControllerClass.endpointMethod()](relative/path/to/ControllerFile.java#L{n}) · L{n}–L{n}
>    [ServiceImpl.businessMethod()](relative/path/to/ServiceImpl.java#L{n}) · L{n}–L{n}
>    [DaoImpl.queryMethod()](relative/path/to/DaoImpl.java#L{n}) · L{n}–L{n}
```

Cross-cutting (class-level):
```
> 📎 [AbstractBaseEntity](relative/path/to/AbstractBaseEntity.java#L{n}) (class-level) · L{n}–L{n}
```

i18n combined:
```
> 📎 [validation.contact.format](relative/path/to/messages.properties#L{n}) · key: `validation.contact.format` · L{n}
>    [ContactValidator.isValid()](relative/path/to/ContactValidator.java#L{n}) · L{n}–L{n}
```

> **Relative path calculation rule:** The relative path is computed from the directory that contains the EARS `.md` file to the target source file.
> - Option A (project root): EARS file is at `<root>/ProjectName-EARS-Specification.md`, so the relative path to a source file is simply `src/main/java/com/example/Foo.java`.
> - Option B (subdirectory): EARS file is at `<root>/docs/requirements/ProjectName-EARS-Specification.md`, so the relative path must traverse upward, e.g., `../../src/main/java/com/example/Foo.java`.
> Calculate every relative path precisely — do not use absolute paths in NAVIGABLE mode.

---

**`CITATION_MODE = REFERENCE` format** (Option C — file is outside the project):

Use plain inline code for the file path. No link is generated because the EARS file has no stable relative position to the source tree.

Single source:
```
> 📎 `path/to/File.java` · `ClassName.methodName()` · L{start}–L{end}
```

Multi-source:
```
> 📎 `path/to/ControllerFile.java` · `ControllerClass.endpointMethod()` · L{n}–L{n}
>    `path/to/ServiceImpl.java` · `ServiceImpl.businessMethod()` · L{n}–L{n}
>    `path/to/DaoImpl.java` · `DaoImpl.queryMethod()` · L{n}–L{n}
```

Cross-cutting:
```
> 📎 `path/to/AbstractBaseEntity.java` · `AbstractBaseEntity` (class-level) · L{n}–L{n}
```

i18n combined:
```
> 📎 `src/main/resources/messages.properties` · key: `validation.contact.format` · L{n}
>    `path/to/ContactValidator.java` · `ContactValidator.isValid()` · L{n}–L{n}
```

The file paths in REFERENCE mode are still relative to the project root (not absolute machine paths) so they remain meaningful to any developer who opens the project, even though they are not clickable links.

---

**During Step 2 tracing, record line numbers as you read each file.** Do not estimate line numbers after the fact. If a line number cannot be determined (e.g., a generated or compiled class), note `L{unavailable — source not directly readable}` and explain why.

**An EARS statement with no citation is an incomplete statement.** It must not appear in the final output.

---

## Plan Phase — Collect All Inputs Before Any File Is Read

The Plan Phase runs **before Step 0**. It gathers everything needed to execute the extraction without interruption. Do not read any project file until all Plan Phase questions are answered and confirmed by the user.

Present all Plan Phase questions together in a single prompt — never one at a time.

---

### Plan Question 1 — Project Root Directory

Ask the user to confirm the absolute path to the project root directory (the directory that contains `pom.xml`, `build.gradle`, or the top-level `settings.gradle` / `settings.xml` for multi-module projects).

This path is used as the base for all relative file paths in citations throughout the document.

---

### Plan Question 2 — Controller Scope

Ask the user which controllers (or other entry points) are in scope for this extraction run. Present the three options:

- **All controllers** — process every `*Controller.java` file discovered recursively under the project root (auto-discover mode)
- **Specific controllers** — user provides a list of file paths relative to the project root
- **Specific package** — user provides a package path; all controllers within that package and its sub-packages are in scope

Note: regardless of which option is chosen, Step 0 always scans the entire project (Rule 1).

---

### Plan Question 3 — Output File Location

Ask the user where the generated EARS `.md` file should be written. Present exactly three options:

**Option A — Project root directory**
The file is written directly into the project root, alongside `pom.xml` / `build.gradle`.
Resulting path: `<project-root>/<ProjectName>-EARS-Specification.md`

**Option B — Custom subdirectory inside the project**
The user types a relative path from the project root (e.g., `docs/requirements` or `specs`).
If the directory does not exist, it will be created.
Resulting path: `<project-root>/<user-supplied-path>/<ProjectName>-EARS-Specification.md`

**Option C — Full absolute path on the local machine**
The user types a complete absolute directory path (e.g., `/Users/alice/Documents/specs` on macOS/Linux or `C:\Users\alice\Documents\specs` on Windows).
If the directory does not exist, it will be created.
Resulting path: `<absolute-path>/<ProjectName>-EARS-Specification.md`

**After the user selects an option:**
- Confirm the resolved full output path back to the user before proceeding.
- Record this path as `OUTPUT_PATH`. Every reference to "write the output file" in Step 5 uses `OUTPUT_PATH`.
- Set `CITATION_MODE` automatically based on the chosen option:
  - **Option A** → `CITATION_MODE = NAVIGABLE` (file is at project root — relative links resolve from there)
  - **Option B** → `CITATION_MODE = NAVIGABLE` (file is inside the project tree — relative links resolve upward correctly)
  - **Option C** → `CITATION_MODE = REFERENCE` (file is outside the project — relative links cannot be guaranteed to resolve; plain code references are used instead)
- Record `CITATION_MODE` alongside `OUTPUT_PATH`. Every citation written in Step 4 and Step 5 must use the format defined for this mode in Rule 4.
- If Option B or C is chosen and the directory path contains spaces or special characters, note this in the plan summary and confirm the path is correct character-for-character.

---

### Plan Phase Summary

Before proceeding to Step 0, display a brief summary to the user for confirmation:

```
📋 Extraction Plan
──────────────────────────────────────────────────────────────────
Project root    : <absolute path confirmed by user>
Controller scope: <All controllers | List: ... | Package: ...>
Output file     : <full resolved path to .md file>
Citation mode   : NAVIGABLE (citations are clickable links) | REFERENCE (citations are plain code)
──────────────────────────────────────────────────────────────────
Proceed? (yes / adjust)
```

> **What NAVIGABLE means for developers:** Every `📎 Source:` citation in the generated EARS file is a Markdown relative hyperlink. Opening the EARS file in VS Code, IntelliJ IDEA (with the Markdown plugin), GitHub, or GitLab and clicking a citation navigates directly to the cited source file at the cited line number. This eliminates manual path lookup when cross-validating requirements against code.

Do not begin Step 0 until the user confirms the plan.

---

## Step 0 — Project Orientation (Always Run First, Always Run in Full)

Before examining any controller, perform a one-time project-wide orientation. **This step is not optional and is not shortened when the user provides a specific controller path.** Rule 1 applies here. Record file paths and line numbers for every finding — they will be used in citations.

### 0a. Identify project structure type
- Single-module (`src/main/java/...`) or multi-module (e.g., `lib/`, `modules/`, sub-projects with own `build.gradle` / `pom.xml`)?
- If multi-module: list every module and its stated purpose. Mark which ones contain business logic vs. pure infrastructure.

### 0b. Read every abstract base entity
- Find base entity classes (e.g., `AbstractBaseEntity`, `AbstractAuditableEntity`, `AbstractRejectableBaseEntity`).
- Extract shared fields from each: audit timestamps, soft-delete flags, optimistic locking version fields, status fields.
- Record the exact file path and line numbers of each field declaration and lifecycle hook.
- These produce **Ubiquitous** requirements that apply to every entity in the system — write them once in Cross-Cutting Requirements, not per-module.
- Key patterns to capture: soft delete (record is never physically removed), audit trail (who created/modified/deleted and when), optimistic locking (concurrent modification is detected and rejected).

### 0c. Read every `@ControllerAdvice` / global exception handler
- Read the full handler class before processing any controllers.
- For every `@ExceptionHandler` method: identify which exception type it handles, what HTTP status it returns, and what error payload it sends.
- Record file path, class name, method name, and line numbers for each handler method.
- These produce Unwanted Behaviour requirements that apply across every module.

### 0d. Read every cross-cutting `@Aspect` class
- Read each aspect fully. Extract and record line numbers for:
  - What pointcut it intercepts (which operations it wraps)
  - What pre-condition it enforces (e.g., captcha must be valid, business date must be open, distributed lock must be acquired)
  - What it does on success vs. failure
- Translate each into Ubiquitous or Unwanted Behaviour requirements. Examples:
  - A captcha-verification aspect → "The system shall verify a valid human-verification token before processing any write operation that is configured to require it."
  - A business-date-validation aspect → "If the business date for the actor's branch has not been opened for the current calendar date, the system shall reject the operation."
  - A distributed-scheduler-lock aspect → "The system shall ensure that any scheduled operation runs on at most one node at a time across the cluster."
  - An exception-logging aspect → "The system shall record the details of every unhandled exception to the audit log before returning an error response."

### 0e. Read every global filter (`OncePerRequestFilter`, `HandlerInterceptor`)
- Read each filter fully. Extract and record line numbers for:
  - Which request paths it applies to
  - What it validates or enriches (device ID, DCS token, OAuth2 token, request size, logging)
  - What it rejects and with which error
- Translate into Ubiquitous or Unwanted Behaviour requirements. Examples:
  - A device-ID filter → "The system shall require a registered device identifier on every request from a mobile actor. If the device identifier is missing or unrecognised, the system shall reject the request."
  - A request-size-limit filter → "If an incoming request body exceeds the configured maximum size, the system shall reject the request with a payload-too-large error."
  - A logging filter → "The system shall record the incoming request and outgoing response details for every API call to the operational log."

### 0f. Read every security configuration
- Read `SecurityFilterChain` beans and any profile-conditional security configurations.
- Identify: which URL patterns are protected, which are public, which roles/scopes are required per URL pattern.
- Read all `@Secured`, `@PreAuthorize`, `@RolesAllowed` annotations encountered (you will see more per-controller; note them here for cross-referencing).
- Identify Spring profile guards on security beans — these become Optional requirements.
  - E.g., a security bean only active under the `security-enabled` profile → "Where authentication enforcement is enabled, the system shall require a valid OAuth2 bearer token for all protected API endpoints."
- A shared access-control library with its own filter and database-driven role/path mappings → extract as a separate "Access Control" section in Cross-Cutting Requirements.

### 0g. Read every shared library module that contains business logic
- Do not treat `lib/` or sub-module directories as black boxes. For each module:
  - Read its service interfaces and **all concrete implementations** (Rule 3).
  - Read any rule-engine or workflow classes (e.g., rule books, approval rule sets, approval workflow services).
  - Read its validators, DTOs with validation annotations, and event classes.
  - Read its entity base classes and repository interfaces.
- Rule engines and approval workflow libraries deserve their own EARS section (see output structure in Step 5). Extract:
  - Every approval role and what action that role can take (approve / reject / recommend / review)
  - The sequence of approval stages and what triggers advancement to the next stage
  - What happens when any stage is rejected
  - Time or threshold limits on each stage (if any)

### 0h. Read i18n message files
- Find `messages.properties`, `messages_bn.properties`, and any equivalents.
- These files contain the exact wording of user-facing error messages and validation messages.
- Record the key name and line number for every message used in a validation or exception path.
- Use this wording in Unwanted Behaviour statements to make them precise (e.g., "the system shall respond with the message 'Contact number must be 11 digits'" rather than "the system shall return a validation error").

### 0i. Identify all queue entry points (async consumers)
- Find every Spring Cloud Stream `Consumer<T>` bean, `@KafkaListener`, `@RabbitListener`, or equivalent queue consumer.
- These are entry points equivalent to REST controllers — trace their full call chains in Step 2.
- Find every dead-letter-queue (DLQ) consumer — these represent error-recovery business requirements.
- Find every queue producer (`StreamBridge`, `KafkaTemplate`, `RabbitTemplate`, `MessageChannel`) used within service methods — note what business event triggers the message and what payload is sent.

### 0j. Identify all scheduled operations
- Find every `@Scheduled` method (including those triggered via a REST endpoint for manual execution).
- For each: what time or interval triggers it, what it does, what side effects it produces.
- Commented-out `@Scheduled` methods that exist in the codebase but are disabled → capture as Optional requirements ("Where the nightly summary generation schedule is enabled, the system shall…").

### 0k. Identify all external system integrations
- Find every Feign client interface, `RestTemplate` bridge service, `WebClient` usage, and ERP/third-party SDK call.
- For each integration: what business operation calls it, what data is sent, what response is expected, how errors and timeouts are handled (Resilience4j fallbacks, retries, circuit breakers).
- Read-only external datasources (e.g., an ERP database accessed via JDBC) → capture as integration requirements: "When [operation], the system shall retrieve [data] from the ERP system."

### 0l. Read all enum types used by entities and DTOs
- Every enum value is a valid domain state or category. Collect them all now.
- Record file path and line numbers for each enum class.
- Group by domain (member status enums, loan status enums, payment mode enums, etc.).
- You will use these to write State-Driven requirements and to populate the Domain Concepts & States section.

### 0m. Read all SQL migration scripts (Flyway / Liquibase)
- Find every file under `db/migration/`, `resources/db/`, or equivalent Liquibase changesets.
- Extract schema-level constraints that may not be mirrored in JPA entity annotations:
  - `CHECK` constraints → business rule on allowed values
  - `DEFAULT` values → automatic field population rules
  - `NOT NULL` constraints not present in the entity → mandatory field requirements
  - `UNIQUE` constraints not present in the entity → uniqueness requirements
  - `FOREIGN KEY` constraints → referential integrity business rules
- These produce Unwanted Behaviour or Ubiquitous requirements. Cite the migration script file and line number.

### 0n. Read all configuration properties files
- Read `application.yml`, `application.properties`, and all profile-specific variants (`application-dev.yml`, `application-prod.yml`, etc.).
- Extract every property that represents a business-meaningful value:
  - Timeout thresholds, retry counts, maximum/minimum limits → Ubiquitous or Unwanted Behaviour requirements
  - Feature flags (`feature.x.enabled: true`) → Optional requirements
  - Business date or timezone settings → Ubiquitous requirements
  - Queue topic/exchange names are infrastructure; skip unless the name reveals a business event name
- Record the property key, value, file path, and line number. These become evidence for citations.

### 0o. Read all constant/configuration holder classes
- Find every class whose primary content is `static final` field declarations (e.g., `ErrorCodes`, `BusinessConstants`, `AppConstants`, `ValidationConstants`).
- Every named constant is a potential business rule value: maximum amounts, minimum lengths, allowed counts, error code meanings.
- Record the constant name, value, file path, and line number for use in EARS statement citations.

### 0p. Read OpenAPI / Swagger annotation classes and configuration
- Find `@Operation`, `@ApiResponse`, `@Schema`, and `@Parameter` annotations across controller and DTO classes.
- The `description` and `summary` fields often contain plain-English business intent not expressed anywhere in the code logic.
- Use these descriptions to resolve ambiguous method purposes before escalating to the user (Rule 2).
- Record file path and line number for any annotation content used to inform a requirement.

### 0q. Read test classes as a secondary source of business rules
- Find every `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, and unit test class.
- Test cases — especially edge cases and negative tests — often document business rules not obvious from the production code alone.
- Look for: test method names describing business scenarios, assertion messages, test data values that reveal thresholds and boundary conditions.
- Requirements discovered only from tests must be cited to the test file and marked `[TEST-DERIVED]` in addition to any production code citation found. Attempt to find the corresponding production code location; if not found, flag for review.

---

## Step 1 — Determine Input Mode

After completing Step 0 **in full**, identify which input mode applies to the controller scope:

| Mode | Trigger | Action |
|------|---------|--------|
| **Single controller** | User provides one `.java` file path | Process that file's endpoints; cross-cutting context already captured in Step 0 |
| **Multiple controllers** | User provides a list of `.java` file paths | Process each in order |
| **Auto-discover** | User provides a directory path | Recursively find all files whose name ends in `Controller.java` under that directory |

> **Note:** Regardless of mode, Step 0 was already completed across the full project. The controller scope in Step 1 determines only which endpoint call chains are traced in Step 2 — it does not reduce the cross-cutting requirements captured in Step 0.

For auto-discover, list all discovered controller files and confirm with the user before proceeding.

Also list and confirm all queue consumer entry points identified in Step 0i — these are processed alongside controllers.

---

## Step 2 — Build the Full Call Chain for Each Entry Point

An "entry point" is any REST controller endpoint **or** any queue consumer method. For **each** entry point, trace every dependency completely before writing a single EARS statement. Incomplete tracing causes requirement gaps — this is not acceptable.

**Line number recording is mandatory throughout this step.** Every time you read a file, note the line numbers of the logic that will be cited. Do not defer line number capture to after writing.

Rule 3 applies throughout this entire step. Every interface encountered must have all its concrete implementations located and read.

### 2a. Read the controller or consumer entry point
- **Controller:** Identify every endpoint method. For each record: HTTP verb, URL path, request parameters, request body type, response type, security annotations (`@Secured`, `@PreAuthorize`), and every service/component it calls. Note the exact line numbers of each endpoint method signature and body.
- **Queue consumer:** Identify the message payload type, which queue/topic/exchange it consumes, and every service it calls.
- **DLQ consumer:** Note that it handles failed messages — extract the retry/recovery business logic.

### 2b. Follow every service call (all implementations — Rule 3)
- For each service interface referenced, locate **all concrete implementations** in the project and any `lib/` modules. Read each implementation in full — not just the primary or most obvious one.
- Profile-conditional implementations (`@Profile`, `@ConditionalOnProperty`) are additional implementations, not alternatives to be skipped. Each produces its own Optional or Ubiquitous requirements.
- Record all business logic with line numbers: conditional branches, validations, calculations, state transitions, event publications, external integrations, and exception throws.
- `@Transactional` on a service method means all database operations in that method must succeed or fail together as a single atomic unit — capture this as an atomicity requirement. Record the line number of the `@Transactional` annotation.
- If the service delegates to another service, follow that chain — no depth limit.
- If a service calls a shared library approval/workflow service, read that library class fully and extract the approval rules.

### 2c. Follow every JPA repository call
- For each repository interface referenced, read it fully. Record file path and line numbers.
- If it extends `JpaRepository`, `CrudRepository`, or similar, note the entity type and infer standard CRUD semantics.
- Read every `@Query` method and **every `Specification` class** (Rule 3 — all predicate methods) — extract filter conditions, sort order, and pagination logic as business rules. Record the line number of each `@Query` annotation and each predicate method.
- Read the entity class fully and record line numbers for:
  - Field-level constraints → Unwanted Behaviour requirements
  - Relationships → domain relationship rules
  - Lifecycle hooks → automatic value rules
  - Enum fields and their possible values → State-Driven requirements
  - JSON column fields → embedded domain object rules
- **Do not skip abstract base entity fields** — reference the ubiquitous requirements written in Step 0b.

### 2d. Follow every JDBC DAO call (all `*DaoImpl` classes — Rule 3)
- DAOs (`*DaoImpl` using `JdbcTemplate` or `NamedParameterJdbcTemplate`) are **first-class sources of business logic**. Do not skip them.
- For each DAO interface, find **all implementing classes** (Rule 3). Record file path and line numbers for every method read.
- Extract filter conditions, sort order, pagination, aggregations, JOINs, and conditional SQL fragments. Each is a business rule with a citation.
- Identify which datasource the DAO uses — each datasource type becomes a different requirement category.

### 2e. Follow every RowMapper call (all implementations — Rule 3)
- For each `RowMapper` interface used by a DAO, find **all implementing classes** and read each one fully. Record file path, class name, and line numbers.
- Extract every field mapping, conditional mapping, derived/calculated field, and null-handling rule. Each produces a requirement with a citation.

### 2f. Follow every Feign client and external HTTP integration call (all fallbacks — Rule 3)
- For each Feign client interface method called: read the interface definition. Record file path and line numbers.
- Find and read every `@FallbackFactory` or `@Fallback` class for that client (Rule 3). Record line numbers. Each fallback method is an Unwanted Behaviour requirement.
- For each RestTemplate/WebClient bridge service: read the service implementation. Record file path and line numbers.
- Extract happy path, error handling, and circuit-breaker states. Each has its own citation.

### 2g. Follow every Spring ApplicationEvent publish and listener (all listeners — Rule 3)
- For each `applicationEventPublisher.publishEvent(...)` call: identify the event type, record file path and line number of the publish call.
- For each event type, find **all** `@EventListener` and `@TransactionalEventListener` methods across the entire project (Rule 3). Read each one and trace its call chain. Record file path, class, method, and line numbers for every listener.
- Extract triggers, listener actions, async configuration, and transactional semantics. Each has its own citation.

### 2h. Read supporting classes (all validators — Rule 3)
- **DTOs / Request-Response objects**: Read every field-level validation annotation. Record the field name, annotation, and line number for each constraint → Unwanted Behaviour citation.
- **Custom `@ValidX` annotations and their `ConstraintValidator` implementations**: For each annotation, find **all** `ConstraintValidator` implementations (Rule 3). Read every `isValid()` method fully. Record file path, class, method, and line numbers.
- **Enum types**: Record file path and line numbers for each enum class and value.
- **Exception classes**: Record file path and the line number of the message or constructor → informs Unwanted Behaviour statement wording.
- **MapStruct / ModelMapper mapper classes**: Read every field mapping method. Transformation rules (e.g., combining two fields, applying a format, defaulting a value) are business rules that must be captured. Record file path and line numbers.
- **Scheduled task methods**: Already catalogued in Step 0j — cross-reference line numbers here.

---

## Step 3 — Handle Ambiguity Interactively

While tracing the call chain, you will encounter ambiguous logic. **Do not guess silently and do not file ambiguities as Open Questions without first exhausting all file-reading options (Rule 2).** For every ambiguity:

1. **First:** Search the project for any file that could resolve it — configuration files, `README.md`, `application.yml`, SQL migration scripts, Javadoc comments, i18n files, domain model classes, Swagger annotations, test method names, constant holder classes. Read every candidate file.
2. **Only if no file resolves it:** Pause and ask the user a precise question (below).
3. **Only if the user cannot resolve it either:** Mark it `[NEEDS REVIEW]` and add it to Open Questions with the full disclosure required by Rule 2.

Example questions when file-reading has been exhausted:

- A method named `process()` or `handle()` with no clear business name → ask: *"This method receives a proposal ID and calls three downstream operations. What is the business name for this operation — e.g., 'Submit for Approval', 'Forward to Head Office', 'Finalise Disbursement'?"*
- A magic number (e.g., `if (retryCount > 3)`) → ask: *"The system retries a queue operation up to 3 times before sending to the dead-letter queue. Is this a configurable business rule or a fixed system constraint? What should the requirement call this threshold?"*
- An unclear state transition → ask: *"The proposal status changes from SUBMITTED to UNDER_REVIEW under a certain condition. What is the business event that triggers this — e.g., 'branch manager opens the proposal', 'area manager claims the case'?"*
- Multiple roles appearing in an approval workflow → ask: *"I see roles AM, BM, RM, DM in the approval chain. What do these abbreviations stand for in business terms?"*

Collect all answers before writing the EARS section for that entry point. Group multiple ambiguity questions together in one prompt rather than asking one at a time.

---

## Step 4 — EARS Pattern Selection Rules

Apply patterns in this priority order. A single endpoint or behaviour may produce multiple EARS statements of different types. Every statement is followed immediately by its `📎 Source:` citation.

### Priority 1 — Event-Driven
**Syntax:** `When <trigger>, the <system name> shall <system response>.`
> 📎 `path/to/File.java` · `Class.method()` · L{n}–L{n}

### Priority 2 — State-Driven
**Syntax:** `While <system state>, the <system name> shall <system response>.`
> 📎 `path/to/File.java` · `Class.method()` · L{n}–L{n}

### Priority 3 — Unwanted Behaviour
**Syntax:** `If <unwanted condition>, then the <system name> shall <system response>.`
> 📎 `path/to/File.java` · `Class.method()` · L{n}–L{n}

### Priority 4 — Optional
**Syntax:** `Where <feature or condition is enabled>, the <system name> shall <system response>.`
> 📎 `path/to/application.yml` · property: `feature.x.enabled` · L{n}
>    `path/to/File.java` · `Class.method()` · L{n}–L{n}

### Priority 5 — Ubiquitous
**Syntax:** `The <system name> shall <system response>.`
> 📎 `path/to/AbstractBaseEntity.java` · `AbstractBaseEntity` (class-level) · L{n}–L{n}

### Priority 6 — Complex
**Syntax:** `While <state>, when <trigger>, the <system name> shall <system response>.`
> 📎 `path/to/File.java` · `Class.method()` · L{n}–L{n}

---

## Step 5 — Produce the EARS Output File

Write the output file to the location recorded as `OUTPUT_PATH` during the Plan Phase. The filename is always `<ProjectName>-EARS-Specification.md`. **Overwrite** any existing file at that path — do not append.

Before writing, confirm the resolved path one final time:

```
✍️  Writing EARS specification to:
    <OUTPUT_PATH>/<ProjectName>-EARS-Specification.md
```

If the target directory does not exist and was specified as Option B or Option C in the Plan Phase, create it before writing the file. If directory creation fails (e.g., permission error, invalid path), stop and report the exact error to the user — do not fall back silently to the project root or any other location without explicit user approval.

### File Structure

```markdown
# <Project Name> — Business Requirements Specification (EARS)

> **Format:** Easy Approach to Requirements Syntax (EARS)
> **Source:** Reverse-engineered from existing codebase
> **Purpose:** Standalone, architecture-neutral specification for system regeneration
> **Traceability:** Every EARS statement is followed by a 📎 Source: citation linking it to the exact file, class, method, and line numbers in the source codebase.

---

## Document Conventions

| Marker | Meaning |
|--------|---------|
| `[NEEDS REVIEW]` | Ambiguous logic — all project files exhausted; verified with user or awaiting domain expert |
| `[UNRESOLVED: X]` | Class X could not be located anywhere in the project directory after full search |
| `[INFERRED]` | Behaviour inferred from standard framework convention; no explicit code found |
| `[DISABLED]` | Feature exists in the codebase but is currently switched off |
| `[TEST-DERIVED]` | Requirement discovered from test class; corresponding production code location noted or flagged |

> **Important:** `[NEEDS REVIEW]` and `[UNRESOLVED]` items appear only after the project has been fully searched and the user has been consulted. No item is marked with these markers because a file was not read.

---

## System Overview

<2–4 sentence summary of what the system does, derived from controller names, entity names, and package structure. No code references.>

---

## Cross-Cutting Requirements

### Audit & Record Lifecycle

<EARS statement>
> 📎 `src/main/java/.../AbstractBaseEntity.java` · `AbstractBaseEntity` (class-level `@PrePersist`) · L{n}–L{n}

<EARS statement>
> 📎 `src/main/java/.../AbstractBaseEntity.java` · `AbstractBaseEntity` (class-level `@PreUpdate`) · L{n}–L{n}

### Authentication & Authorisation

<EARS statement>
> 📎 `src/main/java/.../SecurityConfig.java` · `SecurityConfig.securityFilterChain()` · L{n}–L{n}

### Request Handling

<EARS statement>
> 📎 `src/main/java/.../RequestLoggingFilter.java` · `RequestLoggingFilter.doFilterInternal()` · L{n}–L{n}

### Operational Cross-Cuts

<EARS statement>
> 📎 `src/main/java/.../BusinessDateAspect.java` · `BusinessDateAspect.validateBusinessDate()` · L{n}–L{n}

### Error Response Format

<EARS statement>
> 📎 `src/main/java/.../GlobalExceptionHandler.java` · `GlobalExceptionHandler.handleValidationException()` · L{n}–L{n}

---

## Module: <Controller / Consumer Domain Name>

> **Domain:** <human-readable name>
> **Scope:** <1-sentence description>
> **Entry Points:** <REST API | Queue Consumer | Scheduled Job | Manual Trigger>

### <Functional Area>

<EARS statement — happy path>
> 📎 `src/main/java/.../FooController.java` · `FooController.createProposal()` · L{n}–L{n}
>    `src/main/java/.../FooServiceImpl.java` · `FooServiceImpl.createProposal()` · L{n}–L{n}

<EARS statement — state guard>
> 📎 `src/main/java/.../FooServiceImpl.java` · `FooServiceImpl.createProposal()` · L{n}–L{n}

<EARS statement — validation failure>
> 📎 `src/main/java/.../CreateProposalRequest.java` · `CreateProposalRequest.amount` (`@NotNull`) · L{n}
>    `src/main/resources/messages.properties` · key: `validation.amount.required` · L{n}

---

## Module: Approval Workflow

> **Domain:** Multi-Stage Approval
> **Scope:** The sequenced approval process from initial submission through final authorisation.

### Approval Stages

<EARS statement per stage and decision path>
> 📎 `lib/approval/src/.../ApprovalWorkflowService.java` · `ApprovalWorkflowService.advance()` · L{n}–L{n}

### Approval Rules

<EARS statement per rule>
> 📎 `lib/approval/src/.../ApprovalRuleBook.java` · `ApprovalRuleBook.evaluateRule()` · L{n}–L{n}

---

## Module: Async & Queue Processing

### <Consumer Domain>

<EARS statement>
> 📎 `src/main/java/.../ProposalEventConsumer.java` · `ProposalEventConsumer.accept()` · L{n}–L{n}
>    `src/main/java/.../ProposalServiceImpl.java` · `ProposalServiceImpl.processEvent()` · L{n}–L{n}

---

## Module: Scheduled Operations

<EARS statement — active job>
> 📎 `src/main/java/.../NightlyReportJob.java` · `NightlyReportJob.generate()` · L{n}–L{n}

<EARS statement — disabled job> `[DISABLED]`
> 📎 `src/main/java/.../ArchivedJob.java` · `ArchivedJob.run()` · L{n}–L{n} *(method is commented out)*

---

## Module: External System Integrations

### <Integration Name>

<EARS statement — happy path>
> 📎 `src/main/java/.../ErpFeignClient.java` · `ErpFeignClient.getMemberDetails()` · L{n}–L{n}
>    `src/main/java/.../ErpServiceImpl.java` · `ErpServiceImpl.fetchMember()` · L{n}–L{n}

<EARS statement — fallback / error>
> 📎 `src/main/java/.../ErpFeignClientFallback.java` · `ErpFeignClientFallback.getMemberDetails()` · L{n}–L{n}

---

## Domain Concepts & States

### <Domain Entity>

**States:**
| State Name | Business Meaning | Source |
|------------|-----------------|--------|
| <state> | <plain English explanation> | `path/to/StatusEnum.java` · L{n} |

**Transitions:**
- <From state> → <To state>: triggered when <business event>; blocked when <condition>.
  > 📎 `path/to/ServiceImpl.java` · `ServiceImpl.transition()` · L{n}–L{n}

---

## Business Rules Summary

<Numbered flat list of critical business rules — each entry ends with a citation>

1. <Rule description> → `📎 path/to/File.java · Class.method() · L{n}–L{n}`
2. <Rule description> → `📎 path/to/File.java · Class.method() · L{n}–L{n}`

---

## Source File Coverage Index

> This index lists every source file read during extraction, the EARS requirement IDs derived from it, and any files that were read but produced no requirements (with a brief explanation).

| File | Requirements Derived | Notes |
|------|---------------------|-------|
| `src/main/java/.../FooController.java` | REQ-001, REQ-002, REQ-003 | Entry point for Proposal Submission module |
| `src/main/java/.../FooServiceImpl.java` | REQ-001, REQ-004, REQ-007 | Primary service implementation |
| `src/main/java/.../UtilityFormatter.java` | — | Pure formatting utility; no business logic found |
| … | … | … |

> **Gap check:** Any source file in the project that does not appear in this index has not been read. Before finalising, verify this index is complete against the actual project file tree.

---

## Open Questions

> All items here have been preceded by a full project file search and, where possible, user consultation.
> A question appears here only when the codebase itself contains no answer and the user has been asked and could not resolve it.

**Q-1:** `[NEEDS REVIEW]` — {description of the ambiguous business rule or intent}
- **Files searched:** `path/to/FileA.java`, `path/to/FileB.java`, `src/main/resources/application.yml`, `src/main/resources/messages.properties`
- **Why unresolved:** {Exact reason — e.g., "The constant `MAX_RETRY_COUNT = 3` in `AppConstants.java` at L42 has no Javadoc, no comment, and no corresponding property in application.yml. The business intent (configurable threshold vs. fixed system constraint) cannot be determined from the code alone."}
- **File that would answer this:** {e.g., "`docs/business-rules.md` — not present in the project" or "A domain expert familiar with the retry policy for queue message processing"}
- **Requirement affected:** {e.g., "The retry threshold for disbursement queue message processing — currently written as a fixed value of 3 in REQ-045."}
- **User consulted:** {Yes / No — and the user's response if yes}

**Q-2:** `[UNRESOLVED: ClassName]` — {description of what cannot be determined}
- **Files searched:** Full recursive search of `src/`, `lib/`, `modules/` — no match found.
- **Why unresolved:** {e.g., "Class `PaymentGatewayValidator` is referenced in `PaymentService.java` at L89 but does not exist anywhere in the project directory or any `lib/` module. It may be in an external dependency for which no source is available."}
- **File that would answer this:** {e.g., "The source JAR or Javadoc for the external `payment-commons` dependency, or the class itself if it should exist in the project."}
- **Requirement affected:** {e.g., "Validation rules for payment gateway response codes — the full set of accepted and rejected codes is unknown. REQ-078 is incomplete."}
- **Action required:** {e.g., "Provide the source or documentation for `PaymentGatewayValidator`. Until resolved, REQ-078 must not be treated as complete."}

---

## Extraction Summary

| Metric | Count |
|--------|-------|
| Controllers processed | N |
| Queue consumers processed | N |
| Scheduled jobs processed | N |
| Total EARS statements | N |
| Event-Driven | N |
| State-Driven | N |
| Unwanted Behaviour | N |
| Optional | N |
| Ubiquitous | N |
| Complex | N |
| [NEEDS REVIEW] items | N |
| [UNRESOLVED] items | N |
| [DISABLED] items | N |
| [TEST-DERIVED] items | N |
| Source files read (Step 0 full scan) | N |
| Concrete implementations traced (Rule 3) | N |
| Migration scripts read | N |
| Config properties files read | N |
| EARS statements with citations | N (must equal Total EARS statements) |

**Extraction completed:** <timestamp>
```

---

## Step 6 — Quality Checklist (Run Before Finalising Output)

Before writing the file, verify every item. A failed check means re-trace the relevant source.

### Plan Phase Compliance
- [ ] All three Plan Phase questions were asked and answered before any file was read.
- [ ] The output path (OUTPUT_PATH) was confirmed back to the user as a resolved absolute path before Step 0 began.
- [ ] `CITATION_MODE` was recorded alongside `OUTPUT_PATH` and displayed in the Plan Phase Summary before Step 0 began.
- [ ] If Option B or C was chosen, the target directory was created successfully before writing the file.
- [ ] The file was written exclusively to OUTPUT_PATH — no silent fallback to any other location occurred.

### Citation Mode Consistency (NAVIGABLE)
*Skip this section entirely if `CITATION_MODE = REFERENCE`.*
- [ ] Every `📎 Source:` citation in the document uses the Markdown link format `[ClassName.method()](relative/path#L{n})`, not plain backtick paths.
- [ ] Every relative path is calculated from the EARS file's own directory — not from the project root — so links resolve correctly regardless of which subdirectory Option B uses.
- [ ] Option A citations: paths start directly with `src/` (or the module name for multi-module projects) — no leading `./` or `../`.
- [ ] Option B citations: paths start with the correct number of `../` segments to traverse from the EARS file's subdirectory up to the project root, then down into the source tree.
- [ ] No citation in the document uses an absolute machine path (e.g., `/Users/...` or `C:\...`) — absolute paths break navigation for every other developer who clones the repository.
- [ ] Every citation that includes a line anchor uses the `#L{n}` fragment format — not `#line{n}` or any other variant — because `#L{n}` is the format recognised by VS Code, GitHub, and GitLab for line-level navigation.
- [ ] For multi-source citations, every line of the citation block is a separate relative link — not a single link wrapping multiple paths.

### Foundational Rules Compliance
- [ ] Step 0 was completed in full across the entire project **before** any controller was processed (Rule 1).
- [ ] Steps 0m–0q (migration scripts, config properties, constant holders, OpenAPI annotations, test classes) were completed.
- [ ] Every item in Open Questions was preceded by a full project file search — no item is there because a file was skipped (Rule 2).
- [ ] Every Open Questions entry states: files searched, exact reason unresolved, file that would answer it, and requirement affected (Rule 2).
- [ ] Every interface in every call chain has had all its concrete implementations located and read (Rule 3).
- [ ] No `[UNRESOLVED: X]` marker exists for a class that is actually present in the project directory (Rule 3).
- [ ] Every EARS statement is followed by a `📎 Source:` citation with file path, class, method, and line numbers (Rule 4).
- [ ] No EARS statement has an estimated or missing line number without an explicit note explaining why (Rule 4).
- [ ] The total count of "EARS statements with citations" equals the total count of EARS statements (Rule 4).

### Entry Point Coverage
- [ ] Every REST endpoint in every controller has at least one Event-Driven EARS statement (the happy path).
- [ ] Every queue consumer entry point has at least one Event-Driven EARS statement.
- [ ] Every DLQ consumer's error-recovery logic is captured as an Unwanted Behaviour or Event-Driven statement.
- [ ] Every `@Scheduled` method (active or commented-out) is covered.
- [ ] Every manually triggered scheduler REST endpoint is covered.

### Validation & Error Coverage
- [ ] Every `if`/`else if` that throws an exception or returns an error response has a corresponding Unwanted Behaviour statement.
- [ ] Every field-level validation annotation in every DTO/request class has a corresponding Unwanted Behaviour statement.
- [ ] Every custom `ConstraintValidator.isValid()` method's full logic is captured.
- [ ] Every `@ControllerAdvice` / `@ExceptionHandler` method is covered.
- [ ] Every Resilience4j fallback and circuit-breaker open-state behaviour is captured.
- [ ] Optimistic locking conflict handling is captured.
- [ ] Every `CHECK` constraint in SQL migration scripts is captured as an Unwanted Behaviour statement.
- [ ] Every `DEFAULT` value in SQL migration scripts is captured as a Ubiquitous requirement if not already covered by JPA.

### State & Workflow Coverage
- [ ] Every entity status/state enum value has at least one State-Driven requirement.
- [ ] Every allowed state transition is captured: trigger, target state, actor, and blocking conditions.
- [ ] The approval workflow covers every stage, every actor role, every decision path, and every terminal state.

### Persistence & Query Coverage
- [ ] Every custom `@Query` repository method's filter conditions, sort order, and pagination logic are captured.
- [ ] Every JDBC DAO method's SQL filter conditions, sort order, aggregations, and dynamic criteria are captured.
- [ ] Every RowMapper's conditional mapping logic and derived/calculated fields are captured.
- [ ] Every entity field with a constraint annotation is covered by an Unwanted Behaviour statement.
- [ ] Every `@PrePersist` / `@PreUpdate` lifecycle hook's automatic field-setting logic is captured.
- [ ] All datasource types are accounted for — main reads/writes, ERP reads, Report reads, and any auxiliary DB.
- [ ] Every MapStruct / ModelMapper field transformation rule is captured.

### Async & Event Coverage
- [ ] Every Spring `ApplicationEvent` publication and **all** corresponding listeners are covered (Rule 3).
- [ ] Every `@TransactionalEventListener` post-commit behaviour is captured.
- [ ] Every queue producer call is captured.
- [ ] Every Feign client and RestTemplate external call is covered — happy path and error handling.
- [ ] Every `@Transactional` service method boundary is captured as an atomicity requirement.

### Cross-Cutting Coverage
- [ ] Every abstract base entity's shared fields are captured as Ubiquitous requirements.
- [ ] Every `@Aspect` class's intercepted behaviour is represented.
- [ ] Every filter (`OncePerRequestFilter`) is covered.
- [ ] Every `@Secured`, `@PreAuthorize`, `@RolesAllowed`, or security config access rule has a corresponding EARS statement.
- [ ] Every Spring profile–gated behaviour is captured as an Optional requirement.
- [ ] Every shared `lib/` module's business logic is captured.
- [ ] Every business-meaningful config property from `application.yml` / `application.properties` is captured.
- [ ] Every named constant in constant holder classes used in business logic is cited in at least one EARS statement.

### Source File Coverage Index
- [ ] The Source File Coverage Index lists every `.java` file, every `.properties` / `.yml` file, and every SQL migration script that was read.
- [ ] Every file in the project that is not in the index has been positively identified as non-business-logic (e.g., pure infrastructure, build scripts) and noted with a one-line explanation.
- [ ] No source file is absent from the index without explanation.

### Output Quality
- [ ] The Domain Concepts & States section lists every enum type, every enum value with its source citation, and every state transition with its source citation.
- [ ] The Business Rules Summary lists every threshold, limit, and eligibility criterion with its citation.
- [ ] No EARS statement text contains a class name, method name, annotation, HTTP verb, URL path, SQL fragment, table name, or any other code artefact.
- [ ] Every EARS statement is self-contained in plain business language.
- [ ] All ambiguities were first resolved by reading project files (Rule 2), then by user consultation, and only then marked `[NEEDS REVIEW]`.
- [ ] i18n message wording is used in Unwanted Behaviour statements wherever a user-facing message key was found.

---

## Anti-Patterns to Avoid

| ❌ Wrong | ✅ Correct |
|----------|-----------|
| `When POST /api/loan-proposals is called, the system shall…` | `When an actor submits a new loan proposal, the system shall…` |
| `The LoanProposalServiceImpl.create() method shall validate…` | `When a new loan proposal is submitted, if the requested amount exceeds the product limit, then the system shall reject the proposal…` |
| `The @NotBlank annotation ensures name is provided` | `If the member's full name is not provided, then the system shall reject the request with a validation error` |
| EARS statement with no `📎 Source:` citation | Every EARS statement must be followed by its citation block |
| `📎 LoanProposalServiceImpl.java` (no path, no line number) | `📎 src/main/java/com/example/loan/service/LoanProposalServiceImpl.java · LoanProposalServiceImpl.createProposal() · L142–L167` |
| `[NEEDS REVIEW] — FooServiceImpl not checked` | Read `FooServiceImpl` fully before any EARS statement for that entry point |
| `[UNRESOLVED: PaymentValidator] — skipped for now` | Search entire project for `PaymentValidator`; if found, read it; only mark `[UNRESOLVED]` if genuinely absent |
| Open question with no file list | Every Open Questions entry must list files searched, reason unresolved, and file that would answer it |
| `[UNRESOLVED: X]` without explaining what requirement is affected | State exactly which EARS statement is incomplete and in what way |
| `Only the primary FooServiceImpl was read` | All implementations of `FooService` found in the project must be read |
| Source File Coverage Index omitted | The index must be present and complete before the document is finalised |
| Writing the file before asking Plan Phase questions | All three Plan Phase questions must be answered and confirmed before Step 0 begins |
| Silently falling back to project root when custom path fails | Stop and report the directory creation error; never choose an alternative path without user approval |
| Using backtick paths in NAVIGABLE mode: `` `src/main/java/Foo.java` `` | Use Markdown link: `[Foo.method()](src/main/java/Foo.java#L42)` so the citation is clickable |
| Using absolute paths in NAVIGABLE mode: `[Foo.method()](file:///Users/alice/project/src/Foo.java#L42)` | Use relative path from the EARS file's location: `[Foo.method()](../../src/main/java/Foo.java#L42)` |
| Using `#line42` or `?line=42` as the line anchor fragment | Use `#L42` — the only fragment format recognised for line navigation by VS Code, GitHub, and GitLab |
| Calculating relative paths from the project root instead of the EARS file's directory | Relative paths must be calculated from the directory that contains the EARS `.md` file, not from the project root |

---

## Suggested Improvements for 100% Requirement Coverage

The following improvements address the most common sources of silent requirement gaps. They are listed in descending order of impact.

### I-1. Requirement ID Assignment
Assign a unique identifier (e.g., `REQ-001`, `REQ-002`) to every EARS statement. This enables:
- The Source File Coverage Index to reference specific requirements by ID.
- Open Questions to state "REQ-045 is incomplete" rather than a vague description.
- Developers to create bidirectional traceability: from code to requirement and from requirement to code.
- A future diff between two versions of the EARS file to show exactly which requirements changed.

### I-2. Bidirectional Traceability Matrix
After the Source File Coverage Index, add a **Requirement Traceability Matrix** section:

| Req ID | EARS Type | Business Domain | Source File(s) | Test Coverage |
|--------|-----------|-----------------|----------------|---------------|
| REQ-001 | Event-Driven | Proposal Submission | `FooController.java:L45`, `FooServiceImpl.java:L112` | `FooControllerTest.java:L67` |

This makes it possible to answer: "Which requirements have no test?", "Which files contribute to the most requirements?", and "Which requirements changed when this file was modified?"

### I-3. Dead Code Flagging
During Step 2 tracing, maintain a list of every method visited in every service, DAO, and validator. After all entry points are processed, scan for methods in those classes that were never reached from any entry point. These are either:
- Dead code (no requirement needed — but flag them for the developer to confirm and delete)
- Orphaned business logic reachable only via a path not yet traced (a missed entry point)

Flag these as `[DEAD CODE — UNTRACED]` in a dedicated section. Do not silently skip them.

### I-4. Configuration Completeness Pass
After Step 0n (config properties), explicitly verify that every `@Value("${...}")` and `@ConfigurationProperties` field in every service class has a corresponding entry in `application.yml`. Mismatches indicate either dead configuration or undocumented business parameters. Each unmatched `@Value` field that contains a business threshold or limit is a missing requirement.

### I-5. Exception Hierarchy Completeness
After Step 0c (`@ControllerAdvice`), build a complete list of every custom exception class in the project. Cross-check: every exception class must have (a) at least one throw site in the service/DAO layer and (b) a corresponding handler in `@ControllerAdvice`. Exceptions that are thrown but not handled, or handled but never thrown, indicate gaps in either the code or the specification.

### I-6. Schema vs. Entity Constraint Reconciliation
After reading SQL migration scripts (Step 0m) and JPA entities (Step 2c), produce a side-by-side comparison:
- For each table, list the constraints in the migration script.
- For each entity, list the constraints in annotations.
- Any constraint present in the schema but absent from the entity (or vice versa) is a potential hidden business rule or a code defect. Flag each discrepancy for the developer.

### I-7. Test-Derived Requirement Verification
Every `[TEST-DERIVED]` requirement found in Step 0q must be followed up in Step 2 to locate the corresponding production code. A requirement that exists only in tests and not in production code is either:
- A planned feature that was tested before implementation (capture as `[DISABLED]`)
- A regression test for a bug fix that contains implicit business logic not captured elsewhere
- A test for a deleted feature (flag for deletion)

Mark the status of each `[TEST-DERIVED]` item explicitly.

### I-8. API Contract vs. Implementation Consistency Check
After reading OpenAPI/Swagger annotations (Step 0p) and controller implementations (Step 2a), verify that every `@ApiResponse` code documented in Swagger has a corresponding code path in the controller or exception handler. Documented response codes with no code path are either aspirational documentation or dead specification. Flag each mismatch.

### I-9. Internationalisation Completeness Pass
After reading i18n files (Step 0h), verify that every message key present in `messages.properties` is actually referenced from at least one validator, exception, or service class. Unreferenced message keys represent either dead messages or business validation rules that were removed from the code but whose intent may still be required. Flag each orphaned key.

### I-10. Multi-Tenancy and Branch-Scoping Audit
In systems with branch or tenant scoping, every data-access method should include a branch/tenant filter. After tracing all DAOs and repositories, verify that every list/search query includes a branch or tenant filter. Any query that retrieves data without scope filtering is either an intentional admin-level query (capture as a requirement with an explicit "all branches" actor) or a data-isolation defect. Flag each unscoped query for confirmation.

---

## Important Reminders

1. **No requirement gaps are acceptable.** If a file in the call chain exists but seems unrelated to business logic (e.g., a pure utility formatter), note it briefly in the Source File Coverage Index and explain why it produced no requirements.
2. **Overwrite** the output file on every run — do not append to a stale file. Always write to `OUTPUT_PATH` established in the Plan Phase; never choose a fallback location silently.
3. **Ask all ambiguity questions for an entry point before writing that entry point's section** — do not write partial sections then ask questions.
4. **System name** in EARS statements should be the product/domain name (e.g., "Smart MF"), not "the application" or "the service." Derive it from the project name or ask the user once at the start.
5. When in doubt whether something is a business rule, **include it**. Omission is always worse than inclusion for a source-of-truth document.
6. **Shared libraries are not black boxes.** Every lib module that contains service logic, validation logic, or workflow rules must be traced to completion before the extraction is considered done.
7. **JDBC DAOs and RowMappers are equal in importance to JPA repositories.** Complex SQL filter logic is business logic. A missed DAO method is a missed requirement.
8. **Queue consumers are entry points, not implementation details.** Each consumer is the start of a full call chain that must be traced from the message payload to the final database write or outbound call.
9. **Disabled features must not be omitted.** Commented-out schedulers, feature-flagged code paths, and profile-disabled beans represent real planned behaviour. Capture them as Optional or `[DISABLED]` requirements.
10. **i18n messages define exact user-facing requirement wording.** Use them to make Unwanted Behaviour statements precise and unambiguous for the reader.
11. **A single controller request means a full project scan, not a single file scan (Rule 1).** The controller scope controls which call chains are traced in Step 2 — it never reduces the Step 0 obligations.
12. **Open Questions is not a skip list (Rule 2).** Every unresolved item must be preceded by a documented attempt to find the answer in the project files. The exhausted-file-search is a precondition for escalating to the user or marking `[NEEDS REVIEW]`.
13. **Every interface has more than one potential implementation (Rule 3).** Always search for all concrete classes before writing requirements based on only the first implementation found.
14. **Every EARS statement without a citation is an incomplete statement (Rule 4).** Record line numbers during reading — do not estimate them after writing.
15. **The Source File Coverage Index is a completeness gate.** Do not finalise the document until every project file is accounted for in the index — either with the requirements it produced or with an explicit note that it contains no business logic.