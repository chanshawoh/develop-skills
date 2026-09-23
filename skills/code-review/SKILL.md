---
name: code-review
description: Review code changes against original requirements and project conventions, covering committed, staged, unstaged, and untracked files. Use for PRs, branches, or work in progress; report actionable findings without automatically fixing or committing changes.
---

# Code Review

Evaluate requirements coverage and project constraints separately. Report only evidence-backed findings with a concrete impact.

Communicate and write user-facing deliverables in Chinese by default, unless the user requests another language or the target artifact follows an established language convention.

## Define the review set

Read applicable AGENTS.md instructions, original requirements, acceptance criteria, and the requested scope. Verify the repository, branch, and working tree before reviewing. Do not switch branches, pull/merge, or clean files on your own. Do not treat a baseline from old memory as current.

Choose the appropriate set; a three-dot diff does not include uncommitted work:

| Request | Changes to inspect |
| --- | --- |
| PR or committed branch | Verify the target baseline, use `git diff <base>...HEAD`, and record the compared refs. Do not mix unrelated working-tree changes into a PR-only review. |
| Local work in progress | Inspect `git diff --cached`, `git diff`, and in-scope new files listed by `git ls-files --others --exclude-standard`. |
| Complete current feature, including uncommitted work | Inspect both sets above and read final working-tree content to verify their combined behavior. |

- Use `git status --short` and `--name-status` at each layer to check additions, deletions, renames, and path scope. Ordinary diffs omit untracked files; read relevant contents explicitly. Do not bulk-read credentials or unrelated generated output.
- Review committed changes using the committed tree and local results using the final working tree. Do not mix line numbers or logic from different versions as evidence, or report the same finding repeatedly across layers.
- Adopt and state a baseline established by PR metadata or clear project conventions. Ask only when unresolved target choices would change the conclusion. Local-only changes do not require inventing a main-branch baseline.

## Verify behavior

- Prefer codebase-memory-mcp for code discovery when its index is ready and matches the repository; index first if needed, and fall back to file search when unavailable or insufficient. Trace affected callers and downstream outcomes, verifying that snippets match the reviewed version.
- Map each acceptance requirement to implementation and validation evidence. Identify omissions, deviations, and scope expansion. State the limitation when requirements are unavailable; do not invent acceptance criteria.
- Examine correctness, compatibility, permissions, data integrity, and regression risks with real trigger paths. Do not present personal style, speculative refactoring, or harmless convention differences as defects.
- Read existing tests and run the smallest relevant checks when needed. First verify that commands will not migrate real databases, call production write endpoints, or publish artifacts. Passing tests establish only the behavior they cover.

## Deliver

Order findings by severity. Include location, trigger conditions, actual impact, evidence, and the smallest repair direction. Distinguish newly introduced issues from existing ones; line numbers must match the reviewed version.

Conclude with review coverage, checks actually run, and remaining blind spots. If nothing is found, say no confirmed issues were found; this does not mean risk-free. Never report unrun tests as passing.

Do not edit, stage, or commit by default. When fixes are already requested, continue with repairs and validation within the authorized scope without asking again.
