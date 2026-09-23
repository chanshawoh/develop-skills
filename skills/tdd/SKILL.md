---
name: tdd
description: Use small red/green/refactor cycles for features or defects with observable behavior, especially API contracts, permissions, state transitions, and regression protection. Proceed when existing requirements establish test boundaries; do not force tests onto copy-only, formatting, or low-risk mechanical changes.
---

# Behavior-Driven TDD

Reuse the existing test framework and commands. Complete one valuable behavior slice at a time; do not introduce dependencies or a new test architecture merely to adopt TDD.

Communicate and write user-facing deliverables in Chinese by default, unless the user requests another language or the target artifact follows an established language convention.

## When to proceed directly

- Read applicable AGENTS.md instructions, requirements, implementation, and tests. Prefer codebase-memory-mcp with a ready index for the current repository, indexing first if necessary; fall back to file search when unavailable or insufficient.
- Briefly state the observable behavior, boundaries, and smallest test command, then proceed. When requirements, interface contracts, or prior authorization are sufficient, do not require test-plan approval or permission for each test.
- Ask only about choices that cannot be inferred from existing material and would change business outcomes, such as whether duplicate payments return the previous result or fail. Continue independent work while awaiting an answer; do not guess business rules.
- Prefer public interfaces, service boundaries, or stable pure-function outputs. Do not substitute private-method reflection, line-by-line implementation mirroring, or internal call-count checks for business assertions.

## Red → green → refactor

1. Choose one minimal observable behavior and write a test that distinguishes correct from incorrect results. For bug fixes, first trace the shared implementation and all relevant callers to locate the root-cause layer.
2. Run the test and verify that it fails because the expected behavior is missing. Syntax errors, missing dependencies, and environment failures are not a valid red result. If it already passes, inspect reproduction conditions rather than deliberately breaking code.
3. Implement the minimum change that satisfies the behavior and rerun the same test until it passes. Do not batch all tests first or implement the entire feature before adding tests.
4. Refactor only when useful, preserving public contracts and passing tests. Continue with the next behavior slice. Finish with affected tests and required project checks.

## Test boundaries

- Use existing injection points or lightweight substitutes for unstable boundaries such as time, randomness, and networks; do not mock every internal object. Unit substitutes cannot prove integration correctness for SQL, transactions, or serialization semantics.
- Use the project's isolated test data and environments. Do not target real databases or external write services by default. Preserve assertions that prevent data loss or security regressions.
- Assert observable outcomes and relevant failure paths. Avoid tests that merely check naming, fixed source text, or implementation structure.
- When blocked by the environment, record the actual command, error, and unverified behavior, then continue feasible static checks. Do not claim red/green verification or install global tools indiscriminately.

Report completed behavior, red/green evidence, and uncovered boundaries. Keep implementation, passing tests, commits, pushes, and deployment as separate states. Existing authorization remains valid, but permission to write code does not automatically authorize commits or releases.
