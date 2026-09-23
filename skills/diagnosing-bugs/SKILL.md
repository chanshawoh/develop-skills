---
name: diagnosing-bugs
description: Investigate intermittent, hard-to-reproduce, cross-service, environment, or performance problems through evidence and individually tested hypotheses. Allow logs, configuration, and source analysis before executable reproduction; distinguish confirmed causes from conjecture. Do not force a full investigation onto simple errors with an established cause.
---

# Evidence-Driven Diagnosis

Find the smallest evidence that distinguishes hypotheses instead of repeatedly editing code or restarting services in hope of a fix. If the user says to inspect the cause first ("先检查原因"), stay in read-only diagnosis. If a fix is already requested, proceed within scope when evidence is sufficient.

Communicate and write user-facing deliverables in Chinese by default, unless the user requests another language or the target artifact follows an established language convention.

## Establish the facts

- Read applicable AGENTS.md instructions and establish the symptom, expected behavior, impact, recent changes, and timing. Obtain versions, environment details, and request paths from existing material rather than asking for known information again.
- Prefer existing logs, configuration, stack traces, and monitoring. Preserve necessary time/request correlations while redacting credentials and personal data. Use project-matched, read-only database MCP queries; do not turn diagnosis into data cleanup.
- Prefer codebase-memory-mcp with a ready index for the current repository; index first if needed, and fall back to file search when unavailable or insufficient. Trace actual entry points, shared functions, callers, and downstream behavior rather than stopping at the error line.

## Proceed without reproduction when necessary

When safe reproduction is possible, record the command, inputs, environment, and expected/actual results. Otherwise, record observations and missing conditions, then continue forming hypotheses and investigating read-only evidence. Executable reproduction is not a prerequisite for analysis.

For each key hypothesis, record supporting evidence, counterevidence or gaps, confidence (high/medium/low with reasons), and the next discriminating check. Do not dress guesses in precise-looking percentages.

- Prefer inexpensive checks of hypotheses that best explain the observations. Change one variable at a time.
- Each check should eliminate or strengthen an explanation. If rereading the same evidence does not change the judgment, change the evidence source or identify the actual blocker.
- For performance problems, measure latency, resource usage, or call counts using representative inputs and comparable environments. Do not infer a bottleneck from code appearance alone.
- Keep temporary probes narrowly scoped and their output redacted. Configuration changes, service restarts, dependency installation, and production write calls are not read-only checks. Describe the concrete operation and impact, then determine whether existing authorization covers it. Report unavailable evidence rather than retrying indefinitely.

## Root cause and repair

Separate the symptom, trigger, mechanism, and root cause. Reachable source paths, correlated logs, and configuration contradictions may support a conclusion, but timing correlations or similar names alone do not establish causation.

When repair is authorized and evidence is sufficient, fix the shared root cause with the smallest change and inspect affected callers. Where feasible, add a regression check that fails before the fix. If the original failure cannot be reproduced, state what the new test proves and what it cannot prove; never fabricate successful reproduction.

Validate the repair and related regressions with the same scenario. Remove temporary probes/files added during this work, preserving formal regression tests and the user's existing changes. Do not equate passing tests with production recovery when recovery cannot be confirmed locally.

Report confirmed facts, the root cause or confidence-qualified judgment, verification results, and remaining gaps. State actual changes and their status. Diagnosis or repair does not automatically authorize commits, pushes, deployments, or releases; existing authorization for those actions does not need to be requested again.
