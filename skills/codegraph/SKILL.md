---
name: codegraph
description: Map imports, calls, and dependencies in a codebase. Use when tracing a feature, explaining architecture, or checking which callers a change could affect.
---

# Codegraph

Start with the requested entry point, symbol, or directory. If the user wants a repository overview, map top-level packages and their entry points first. State the scope and the revision or working tree examined.

1. Locate definitions and references with the project's language tools or a text search. Read the surrounding source to resolve aliases, re-exports, and similarly named symbols.
2. Follow imports, calls, or registrations in the direction the question requires. For change impact, trace incoming callers. For execution flow, trace outgoing calls. Stop at external interfaces and label them.
3. Record each relationship as source, relation, target, and evidence (repository-relative file and line). A matching name alone is insufficient. Flag runtime dispatch and configuration-dependent links when the target cannot be resolved.
4. Return a small Mermaid flowchart with labeled arrows and a table of evidence. Group large graphs by module. Identify cycles, unresolved targets, and any excluded directories that affect the answer. For a single node with no verified links, report the searches that established that result.
5. Verify each arrow against its source before delivery. Include a short answer to the original question and save a graph file only if requested.
