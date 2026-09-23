---
name: domain-modeling
description: Model domain terminology, rules, state transitions, and boundaries from real requirements, code, and business scenarios. Use for ambiguous business concepts, complex requirements, or explicit domain-modeling requests; do not expand routine CRUD or naming changes into comprehensive modeling.
---

# Domain Modeling

Build enough shared language to support the current decision. Do not introduce DDD layers, event buses, or new entities by default.

Communicate and write user-facing deliverables in Chinese by default, unless the user requests another language or the target artifact follows an established language convention.

## Start from evidence

- Read applicable AGENTS.md instructions, existing glossaries, requirements, and the current scope. Treat historical records as leads; verify facts that may have changed against current evidence.
- Before using available codebase-memory-mcp tools, confirm that the index matches the current repository root and is ready; index an unindexed repository first. Prefer symbols, call paths, and snippets. Fall back to file search when tools are unavailable, coverage is insufficient, or the query concerns configuration or text. Table names, class names, and graph relationships alone do not establish business meaning.
- Follow concrete scenarios through entry points, rules, persistence, and observable outcomes. Prefer project-matched, read-only database MCP queries when database verification is needed; modeling does not require modifying data.
- Separate confirmed facts, candidate interpretations, and unresolved decisions. Attach source paths, requirement IDs, or query evidence to key rules; never invent business rules.

## Refine the model

1. Describe who does what, under which conditions, and with what result, using a normal scenario and necessary failure scenarios.
2. For ambiguous terms, record definitions, aliases, context, and counterexamples that prevent confusion. The same term may have different meanings in different contexts; do not force global uniformity.
3. Extract only the entity identities, values, constraints, state transitions, and responsibility boundaries required by those scenarios. Distinguish current implementation from target requirements and flag conflicts.
4. Test the model against scenarios. Examine ownership, illegal transitions, duplicate requests, and similar concerns according to actual risk. Proceed when existing evidence is sufficient; ask only about unresolved ambiguities that affect business outcomes.

## Deliver and maintain

- Default to a concise glossary and rule/state description, preserving key evidence and open decisions. For simple questions, provide only the necessary conclusion.
- Reuse existing project documentation locations. When the user explicitly selects Obsidian or the target is inside a confirmed vault, follow its rules, write with available Obsidian tools, and read back the result. Do not create a duplicate PRD or mandate CONTEXT.md.
- Record an ADR only for an architectural tradeoff worth tracking over time. Reuse the existing format and capture context, choice, alternatives, and consequences.
- Modeling alone does not authorize refactoring, migrations, commits, or releases. If implementation is also requested, continue within the established scope without requesting authorization already given.
