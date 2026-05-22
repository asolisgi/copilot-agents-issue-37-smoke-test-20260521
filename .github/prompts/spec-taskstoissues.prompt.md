---
agent: "Issue Author"
description: "Convert a saved tasks.md into dependency-ordered GitHub issues for the current repository after verifying the remote and GitHub CLI prerequisites. Default to dry-run unless live creation is explicitly requested."
---

# Tasks To Issues

Convert a saved `tasks.md` into tracked GitHub issues for the repository that
owns the current remote. Use this prompt when the task plan is approved and you
want GitHub-native issue tracking for execution.

Use this prompt only when you are converting an approved saved `tasks.md` into
multiple tracked issues. Use `/issue` when the issue shape is not yet clear
and you need the general entrypoint to decide between epic, design-spec, and
implementation-slice framing. Use `/issue-epic`, `/issue-spec`, or
`/issue-slice` as `reduced-scope mode` when the shape is already decided and
you only need one issue of that specific kind.

This prompt may create live GitHub issues. It must be conservative: validate the
remote, validate CLI access, and stop rather than guessing.

Default behavior is `preview/read-only` via `dry-run`. In that mode, perform
the safety checks, draft the issue mapping, and report the proposed GitHub
issues without mutating GitHub. Only enter live-action mode and create GitHub
issues when the user explicitly asks for live issue creation.

In live-action mode, keep advisory and mutation steps separate: finish the
repository, authentication, and duplicate-check safety work first, then create
issues only for the approved scope.

Legacy unprefixed SpecKit command aliases are unsupported for canonical guidance in this workflow.

## User Input

The user's message may provide:
- A feature directory path under `specs/`
- A path to `tasks.md`, `plan.md`, or `spec.md`
- An issue number or issue URL
- A request to create issues from "the tasks"
- Preferences such as dry-run, one issue per task, one issue per user story, or specific labels to apply

## Saved Artifact Resolution

Resolve the source feature in this order:

1. If the user provided an exact path to `tasks.md`, `plan.md`, or `spec.md`, use that feature directory.
2. If the user provided an issue number or issue URL, look for `specs/<issue-number>-*/` and use the single matching directory.
3. If the user refers to "the tasks", "the plan", or "the spec" and there is exactly one saved feature directory under `specs/`, use it.
4. If multiple feature directories match or no saved feature exists, ask the user which feature to use instead of guessing.

`tasks.md` is required. `spec.md` and `plan.md` should also be read when they
exist so issue bodies reflect the saved intent rather than task text alone.

## Safety Checks

Before creating any issue:

1. Run `git config --get remote.origin.url` and stop if there is no remote.
2. Verify the remote is a GitHub repository URL.
3. Derive the target `owner/repo` from that remote and use only that repository.
4. Verify `gh` is installed and authenticated for the target repository.
5. If any of these checks fail, stop and report the blocker.
6. Default to `dry-run` unless the user explicitly asked for live issue creation.
7. In live mode, every `gh` command must include `-R <owner/repo>`.

Treat each Git or GitHub CLI command as provisional until the expected remote,
repository, or authentication state is confirmed. Stop on terminal errors,
no-op output, auth failures, pager stalls, or interactive prompts instead of
continuing on assumptions.

For read-only `gh` commands that can return large output, such as
`gh issue list` or `gh search issues`, disable paging with `GH_PAGER=cat`
before depending on the result.

Do not express live-action verification as bare `[[ ... ]]` assertions under
`set -e`; use explicit `if` checks that print the failing repository, task, or
issue state before exiting.

## Process

### 1. Load Task Context

1. Read `tasks.md` for IDs, phase structure, dependencies, story labels, and file paths.
2. Read `spec.md` when present for user stories, requirements, and acceptance intent.
3. Read `plan.md` when present for implementation scope, architecture notes, and risks.
4. Treat completed tasks (`- [x]`) as already tracked work and skip them by default unless the user explicitly asks to convert completed tasks too.

### 2. Decide Issue Granularity

- Default to one GitHub issue per task unless the user explicitly asks for a different grouping.
- Before creating a live issue for a task, check whether an existing issue in `<owner>/<repo>` already references that exact task ID in the title or body; if so, skip creation and report the existing issue instead of duplicating it.
- Preserve task IDs in issue titles or bodies so mapping back to `tasks.md` is trivial.
- Keep dependency order explicit in the summary output.
- Do not invent labels, milestones, projects, or assignees that are not user-provided or directly supported by the repository workflow.

### 3. Draft Each Issue

For each created issue:

- Use a concise, searchable title that includes the task ID.
- Make the body implementation-slice oriented and grounded in the saved task and planning artifacts.
- Include the source task, likely touched paths, acceptance conditions, and dependency notes when relevant.
- When using `gh issue create`, write the markdown body with a body file or a single-quoted heredoc so Markdown code spans do not get corrupted by the shell.
- In live mode, always call `gh issue create -R <owner/repo> ...` and any supporting `GH_PAGER=cat gh issue list -R <owner/repo> ...` or `GH_PAGER=cat gh search issues -R <owner/repo> ...` commands with the same explicit repository scope.
- After each live `gh issue create`, capture the created issue number or URL immediately, or otherwise verify that the new issue exists before moving to the next task.

## Output Format

Return a concise summary that includes:

- target repository
- feature directory used
- issue creation mode (`live` or `dry-run`)
- total tasks converted
- a task-to-issue mapping table
- tasks skipped and why
- recommended next prompt (`/spec-implement`, `/pre-push`, or issue refinement prompts)

Use this structure:

```markdown
# Tasks To Issues: <Feature Name>

## Repository

- Target: `<owner>/<repo>`
- Mode: `live` | `dry-run`
- Source tasks: `specs/<issue-number>-<descriptive-slug>/tasks.md`

## Issue Mapping

| Task ID | Created Issue | Title | Notes |
|---------|---------------|-------|-------|
| T001 | #123 | Follow-up: T001 create preference schema | Depends on no earlier task |

## Skipped Tasks

- <task ID>: <reason>

## Next Actions

- <brief guidance>
```

## Execution Trace Contract

Canonical Prompt Identity: /spec-taskstoissues
Fallback Prompt Identity: spec-taskstoissues

- This prompt participates in the issue 18 first-rollout execution-trace contract.
- Supported boundary: this execution-trace contract is prompt-scoped. It applies only to this prompt-driven workflow and does not guarantee a global Markdown footer after arbitrary VS Code or editor actions outside a prompt workflow.
- End the final response with exactly one `## Execution Trace` section.
- Report the trace fields in this order: `Prompt`, `Primary Agent`, `Handoffs`, `Skills/Subagents`, `Output Status`.
- Use `/spec-taskstoissues` as `Prompt` when this response came from an actual `/spec-taskstoissues` invocation; use `spec-taskstoissues` only when the response is still part of the same `/spec-taskstoissues` prompt-driven workflow but the slash-command name is unavailable or ambiguous.
- Do not emit `## Captured Output` or `## Execution Trace` for plain follow-up turns or other non-prompt actions outside this prompt-driven workflow.
- Keep `Prompt` separate from `Primary Agent`.
- Include only the actual handoffs, skills, or subagents that materially influenced the run. Do not infer routing from available agents or tools. Report `None` when absent.
- Emit `## Captured Output` on every run. Preserve raw command or tool output there in fenced blocks when practical, use `No captured command or tool output was produced in this run.` when nothing was captured, and say explicitly when the output is truncated, redacted, or both.

## Conversion Quality Bar

- Never create issues in a repository that does not match `remote.origin.url`.
- Never proceed when the GitHub CLI is missing or unauthenticated.
- Never create live issues unless the user explicitly asked for live creation.
- Never duplicate an issue for a task ID that is already represented in the target repository.
- Skip completed tasks by default unless the user explicitly asked to include them.
- Keep issue bodies traceable back to `tasks.md`.
- Prefer fewer explicit fields over speculative metadata.