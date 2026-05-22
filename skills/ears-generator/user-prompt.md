Generate an EARS requirements document for the controller(s) listed below,
using the methodology in your instructions.

## Repository
[path, or "available in current working directory"]

## Controllers in scope for this run
1. [path/to/FirstController]
2. [path/to/SecondController]
   ...

## Out of scope (optional)
Modules, packages, or paths to exclude from traversal even if referenced:
- [e.g., "legacy/* — being deprecated, do not document"]
- [leave blank if nothing is out of scope]

## Feature area name (optional)
[e.g., "Order Management". If omitted, derive a concise name from the
controllers and their primary domain entities, and report the chosen name
in Section 1.]

## Deliverable
Produce the consolidated Markdown document per the 16-section structure
defined in your system prompt. Before writing the document, output a brief
preamble containing:
  1. Detected stack, language, build system, framework version, persistence
     layer, and security framework.
  2. Multi-module layout summary.
  3. Chosen feature area name (if you derived it).
  4. The transitive file-traversal plan: every file you intend to read,
     grouped by Step (1 controller surface, 2 services, 3 domain, 4 cross-
     cutting, 5 integrations, 6 config, 7 corner cases).
  5. Any external systems you discovered during traversal planning.

Then produce the document.