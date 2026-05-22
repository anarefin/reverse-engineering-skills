# Reverse Engineering Skills

Cursor Agent Skills for extracting business requirements from legacy Java codebases and mapping them to modern architectures. Each skill guides an AI agent through **lossless reverse engineering** — producing standalone [EARS](https://alistairmavin.com/ears/) (Easy Approach to Requirements Syntax) specifications that can serve as the source of truth for re-implementing a system in DDD, CQRS, Event Sourcing, or any other target architecture.

## What These Skills Do

Legacy applications encode business rules across controllers, services, validators, security configs, migrations, and i18n files. These skills automate the tedious work of tracing that logic and writing it down in plain, testable requirement statements.

The typical workflow:

```
Existing codebase  →  EARS specification  →  DDD/CQRS/ES EARS specification  →  New implementation
     (skills)              (.md file)              (ears-to-ddd skill)           (your project)
```

Every reverse-engineering skill follows the same core principles:

- **Transitive analysis** — start from controllers (or UI entry points) and follow the full call chain through services, repositories, validators, and integrations.
- **Technology-agnostic language** — requirement text uses "the system shall…" with no framework or class names in the statements themselves.
- **Contract preservation** — REST paths, HTTP methods, field names, validation messages, and business constants are kept intact because they define the external contract.
- **Completeness over speed** — missing a validation rule or edge case is treated as a defect, not an acceptable shortcut.

## Skills

| Skill | Directory | Source stack | Best for |
|-------|-----------|--------------|----------|
| **Spring Boot → EARS** | [`skills/springboot-to-ears/`](skills/springboot-to-ears/) | Java Spring Boot | Full-project or controller-scoped extraction with mandatory project-wide scan and per-requirement source citations |
| **Java EARS with DDD** | [`skills/java-ears-with-ddd/`](skills/java-ears-with-ddd/) | Java Spring Boot 3.x (Maven/Gradle) | Controller-driven EARS generation targeting a DDD/CQRS/ES reimplementation |
| **Grails EARS with DDD** | [`skills/ears-with-ddd-together/`](skills/ears-with-ddd-together/) | Grails 2.5.x | Same DDD-oriented output as above, tuned for Grails controllers and GORM |
| **Jmix → EARS** | [`skills/jmix-to-ears/`](skills/jmix-to-ears/) | Jmix 2.x / Spring Boot 3 | REST controllers, Jmix Generic REST API endpoints, and Vaadin Flow UI views |
| **EARS Generator** | [`skills/ears-generator/`](skills/ears-generator/) | Grails or Spring Boot | General-purpose generator with a 16-section document structure and a reusable user prompt template |
| **EARS → DDD** | [`skills/ears-to-ddd/`](skills/ears-to-ddd/) | EARS input (any) | Converts a layered-architecture EARS spec into a DDD/CQRS/Event-Sourcing EARS spec using `bits.ddd` patterns |

### Choosing a skill

- **Spring Boot project, need maximum traceability** → `springboot-to-ears` (includes `📎 Source:` citations back to the codebase).
- **Spring Boot 3.x, starting from specific controllers** → `java-ears-with-ddd`.
- **Grails 2.5.x codebase** → `ears-with-ddd-together` or `ears-generator`.
- **Jmix app with REST or Vaadin screens** → `jmix-to-ears`.
- **Already have an EARS file, want DDD architecture mapping** → `ears-to-ddd`.

## Installation

These are [Cursor Agent Skills](https://cursor.com/docs/context/skills). Install them so Cursor can discover and invoke them during agent sessions.

### Personal (all projects)

Copy or symlink each skill directory into your personal skills folder:

```bash
git clone https://github.com/anarefin/reverse-engineering-skills.git
cd reverse-engineering-skills

# Copy all skills
cp -r skills/* ~/.cursor/skills/

# Or symlink to stay up to date with the repo
ln -s "$(pwd)/skills/springboot-to-ears" ~/.cursor/skills/springboot-to-ears
# repeat for other skills…
```

### Project-scoped (team sharing)

Place skills inside the target repository:

```bash
mkdir -p /path/to/your-project/.cursor/skills
cp -r skills/* /path/to/your-project/.cursor/skills/
```

Skills become available once Cursor reloads or you start a new agent session.

## Usage

Invoke a skill by name in the Cursor agent chat, or describe the task in natural language — the agent matches your request to the skill's `description` field.

### Example: reverse engineer Spring Boot controllers

```
Use springboot-to-ears to extract EARS requirements from these controllers:
- src/main/java/com/example/order/OrderController.java
- src/main/java/com/example/order/OrderItemController.java

Write the output to docs/order-management-EARS.md
```

### Example: generate EARS with the prompt template

The [`ears-generator/user-prompt.md`](skills/ears-generator/user-prompt.md) file provides a structured prompt you can fill in:

```
Generate an EARS requirements document for the controller(s) listed below…

## Controllers in scope for this run
1. grails-app/controllers/com/example/LoanController.groovy
```

### Example: convert EARS to DDD

```
/ears-to-ddd docs/loan-proposal-EARS.md
```

The `ears-to-ddd` skill runs through eight decision phases (aggregate design, commands, events, validation, status lifecycle, and more). Supporting references:

- [`PHASE-GUIDE.md`](skills/ears-to-ddd/PHASE-GUIDE.md) — decision logic and question templates per phase
- [`OUTPUT-TEMPLATE.md`](skills/ears-to-ddd/OUTPUT-TEMPLATE.md) — structure for the generated DDD EARS file

Output is written to `docs/{domain-name}-DDD-EARS.md` unless you specify another path.

## Project Structure

```
reverse-engineering-skills/
├── README.md
└── skills/
    ├── springboot-to-ears/
    │   └── SKILL.md
    ├── java-ears-with-ddd/
    │   └── SKILL.md
    ├── ears-with-ddd-together/
    │   └── SKILL.md
    ├── jmix-to-ears/
    │   └── SKILL.md
    ├── ears-generator/
    │   ├── SKILL.md
    │   └── user-prompt.md
    └── ears-to-ddd/
        ├── SKILL.md
        ├── PHASE-GUIDE.md
        └── OUTPUT-TEMPLATE.md
```

Each skill directory contains a `SKILL.md` with YAML frontmatter (`name`, `description`) and detailed agent instructions. Some skills include supplementary reference files that the agent reads during execution.

## EARS Patterns

All skills produce requirements using the standard EARS patterns:

| Pattern | Template |
|---------|----------|
| Ubiquitous | The system shall \<response\>. |
| Event-driven | When \<trigger\>, the system shall \<response\>. |
| State-driven | While \<state\>, the system shall \<response\>. |
| Optional feature | Where \<feature is included\>, the system shall \<response\>. |
| Unwanted behavior | If \<unwanted condition\>, then the system shall \<response\>. |

Requirements are numbered (e.g. `REQ-ORDER-014`), atomic, and written in testable language with quantified thresholds where the source code defines them.

## Requirements

- **Cursor** with Agent mode and file system access to the target codebase
- The codebase being analyzed must be available locally (these skills read source files directly; they do not work from pasted snippets alone for full extraction)

## Contributing

Add or refine skills by following the [Cursor skill authoring guide](https://cursor.com/docs/context/skills). Each skill lives in its own directory with a `SKILL.md` entry point. Keep descriptions specific about trigger phrases and supported stacks so the agent selects the right skill automatically.

## License

See repository settings on GitHub for license information.
