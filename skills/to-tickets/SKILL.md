---
name: to-tickets
description: Split larger features, cross-module requirements, or phased plans into independently verifiable vertical tasks with dependencies, scope, and acceptance evidence. Use for explicit ticket breakdown or multi-stage delivery requests; do not automatically split simple fixes or small CRUD work into tickets.
---

# Split Work by Business Outcome

Derive deliverable, verifiable slices from confirmed requirements. Do not default to GitHub Issues or mechanically create separate frontend, backend, and database tickets.

Communicate and write user-facing deliverables in Chinese by default, unless the user requests another language or the target artifact follows an established language convention.

## Build a reviewable task set

1. Read applicable AGENTS.md instructions, requirements/PRDs, existing tasks, and completion evidence. Verify scope and non-goals; do not list completed behavior as new implementation work.
2. Inspect relevant entry points and call paths as needed. Prefer codebase-memory-mcp with a ready index for the current repository; index first if needed and fall back to file search when unavailable or insufficient. Do not explore the entire repository just to split tickets.
3. Start with the smallest end-to-end path, then extend rules, failure paths, and integrations. Give every ticket a clear business outcome. Separate a technical prerequisite only when it actually blocks a business slice, stating what it unblocks.
4. Express dependencies with stable local IDs and ensure there are no cycles or dangling references. Mark work that can run in parallel. Address unknown technical risks with short investigation tasks and explicit exit criteria; do not invent estimates, assignees, or platform IDs.

Reuse an existing template where available. Each ticket should include:

- Title and business outcome.
- Requirement source, scope, and non-goals.
- Observable acceptance criteria, using Given/When/Then when helpful, and a verification method.
- Prerequisites and verified related modules or interfaces.
- Unknowns that materially affect delivery; omit placeholder sections when none exist.

Check for requirement gaps, duplicates, and acceptance criteria that depend on unlisted prerequisites. Let independently verifiable outcomes determine ticket count; do not create tickets merely to meet a granularity target.

## Choose the destination

- Default to complete ticket drafts in the response. Write to an existing project file when the user specifies one. A breakdown request alone does not authorize creating remote tickets.
- When the user explicitly requests creation in Yunxiao (云效), use available Yunxiao MCP tools and verify the organization, project/spaceId, work-item type, and existing similar tasks. Do not hardcode historical project IDs or default back to GitHub.
- Use GitHub, GitLab, or another platform when explicitly selected. Prepare complete, reviewable drafts before creation. If the destination, required fields, and authorization are already clear, execute without asking for another confirmation.
- When Obsidian is specified or the destination is in a confirmed vault, follow project instructions and existing requirement/task indexes; write with available tools and read back. Otherwise, do not create a vault project or duplicate PRD.
- After partial success or an uncertain remote response, inspect created results before retrying to avoid duplicates. Record local-to-platform ID/link mappings, then set dependencies supported by the platform. If tools are unavailable, deliver the drafts and state that synchronization was not performed.

Distinguish implementation, validation, integration, deployment, and business acceptance. Do not automatically append commit, push, or release steps. Splitting tickets does not authorize implementing all of them.
