---
agent: "Issue Author"
description: "Draft GitHub implementation-slice issues for bounded, executable work. Biases strongly toward the smallest shippable change, dependency clarity, concrete risks, and testable acceptance criteria."
---

# Implementation Slice Issue Authoring

Draft a GitHub issue for a bounded implementation step beneath an epic or spec.
This is a specialized variant of `/issue` and should default to the smallest
useful implementation slice unless the user explicitly asks for a broader epic or
design artifact.

Use this prompt as `reduced-scope mode` when the target issue is already known
to be one bounded implementation slice. If the shape is still unclear, start
with `/issue`; if the work is actually an epic or shared design issue, use
`/issue-epic` or `/issue-spec` instead.

## User Input

The user's message may include:
- A follow-up issue beneath an epic or spec
- A concrete backend, frontend, API, data, migration, or policy slice
- A request to decompose a broad issue into smaller executable steps
- Constraints, dependencies, or acceptance criteria for one implementation unit
- Related parent issues, blocked-by issues, or rollout boundaries

---

## Bias

Bias heavily toward:
- The smallest independently trackable change that delivers real progress
- Clear parent/consumer and dependency relationships
- Proposed change, affected surfaces, and concrete risks
- Testable acceptance criteria and explicit out-of-scope boundaries
- Direct implementation follow-through rather than design prose

Bias away from:
- Broad initiative framing better suited to an epic
- Shared abstraction discussion better suited to a spec issue
- Multi-phase roadmaps and large sub-issue trees
- Architecture exposition that does not change what gets built now

If the requested issue is too broad to be executable in one focused slice,
shrink it. If needed, name the additional slices as follow-up issues and draft
only the first slice unless the user asks for all of them.

## Process

### 1. Bound The Slice

Before drafting:

1. Read the directly relevant parent issues, specs, and notes named by the user.
2. State the concrete implementation outcome in one sentence.
3. Identify the owning scope of the change: backend, frontend, API, data, policy,
   integration, or test coverage.
4. Identify what this slice depends on and what it unblocks.
5. Trim anything that belongs in a later slice.
6. Capture GitHub metadata only when justified: issue type, labels, parent issue,
   blocked-by relationships, project, milestone, and assignee.

### 2. Shape The Slice

Use this default implementation-slice section set:

- Summary
- Problem
- Proposed Change
- Acceptance Criteria
- Related Work

Add these only when they materially help the issue:

- Scope Decisions
- Affected Surfaces
- Dependencies
- Risks
- Rollout / Validation Notes
- Out Of Scope For First Implementation

Do not emit empty headings. A bounded slice should read like a bounded slice.

### 3. Slice Writing Rules

1. Start with a decisive title, usually `Follow-up: <bounded implementation step>`
   or `Feature: <implementation outcome>`.
2. Describe the specific change this issue will land, not the entire parent initiative.
3. Use explicit dependency language: blocked by, blocks, parent/consumer, related.
4. Keep the scope small enough that ownership and completion are obvious.
5. Prefer behavior, interfaces, and data movement over abstract aspirations.
6. Put related future work in `Suggested follow-up issues`, not in this issue's scope.
7. Use task lists only for local checklists; use separate issues for separately tracked work.
8. Prefer 5-7 headings unless the slice genuinely needs more structure to stay reviewable.

### 4. Acceptance Criteria

Implementation-slice acceptance criteria should be executable and falsifiable.
Criteria should:

- Describe the behavior, interface, persistence change, or UI outcome that must exist
- Cover error paths or edge cases when the slice touches them
- Be narrow enough that completion of this one issue is unambiguous
- Avoid umbrella wording that really belongs in a parent epic or spec

### 5. Metadata Guidance

Prefer these metadata choices when supported by the source material:

- Issue type: `enhancement`, `task`, or repo-specific implementation type
- Labels: domain labels like `backend`, `frontend`, `api`, `architecture`, `compliance`
- Assignee: only when ownership is explicit
- Dependencies: parent epic/spec, blocked-by issues, rollout gates
- Milestone or Project: only when the slice belongs to a tracked delivery lane

---

## Output Format

```markdown
Title: Follow-up: <bounded implementation step>

Suggested issue type: <issue type, if applicable>

Suggested labels:
- <domain label>
- <domain label>

Suggested assignees:
- <user or team>

Suggested milestone: <milestone, if applicable>

Suggested project:
- <project, if applicable>

Suggested dependencies:
- blocked by #<issue>
- blocks #<issue>

Body:
# Follow-up: <bounded implementation step>

## Summary
<1-2 short paragraphs>

## Problem
<what is missing right now>

## Proposed Change
<the bounded implementation>

## Affected Surfaces
<include only when naming data, API, UI, migration, or policy surfaces helps bound the work>

## Dependencies
<what must exist first and what this unblocks>

## Risks
<local risks and mitigation>

## Retention, Deletion, And Auditability
<retention, deletion, redaction, and audit constraints>

## External Connector Compatibility
<connector mappings, interoperability, and external system constraints>

## Architecture Notes
<architectural direction and local design constraints>

## Acceptance Criteria
- [ ] <criterion 1>
- [ ] <criterion 2>
- [ ] <criterion 3>

## Out Of Scope For First Implementation
- <item>
- <item>

## Related Work
- Parent/consumer: #<issue>
- Related: #<issue>
- Blocked by: #<issue>
- Blocks: #<issue>

Suggested follow-up issues:
- <next slice 1>
- <next slice 2>
```

## Execution Trace Contract

Canonical Prompt Identity: /issue-slice
Fallback Prompt Identity: issue-slice

- This prompt participates in the issue 18 first-rollout execution-trace contract.
- Supported boundary: this execution-trace contract is prompt-scoped. It applies only to this prompt-driven workflow and does not guarantee a global Markdown footer after arbitrary VS Code or editor actions outside a prompt workflow.
- End the final response with exactly one `## Execution Trace` section.
- Report the trace fields in this order: `Prompt`, `Primary Agent`, `Handoffs`, `Skills/Subagents`, `Output Status`.
- Use `/issue-slice` as `Prompt` when this response came from an actual `/issue-slice` invocation; use `issue-slice` only when the response is still part of the same `/issue-slice` prompt-driven workflow but the slash-command name is unavailable or ambiguous.
- Do not emit `## Captured Output` or `## Execution Trace` for plain follow-up turns or other non-prompt actions outside this prompt-driven workflow.
- Keep `Prompt` separate from `Primary Agent`.
- Include only the actual handoffs, skills, or subagents that materially influenced the run. Do not infer routing from available agents or tools. Report `None` when absent.
- Emit `## Captured Output` on every run. Preserve raw command or tool output there in fenced blocks when practical, use `No captured command or tool output was produced in this run.` when nothing was captured, and say explicitly when the output is truncated, redacted, or both.

## When Not To Use This Prompt

- The user needs a coordinating umbrella issue -> use `/issue-epic`
- The user needs a shared design or abstraction issue -> use `/issue-spec`
- The user needs phased implementation planning across many slices -> use `/spec-spec`, then `/spec-plan`, then `/spec-tasks`