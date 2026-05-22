---
agent: "Issue Author"
description: "Draft GitHub design/spec issues for shared abstractions and platform models. Biases strongly toward problem framing, recommendation, concept definition, invariants, subsystem guidance, and follow-up implementation slices."
---

# Spec Issue Authoring

Draft a GitHub issue that captures a shared design, abstraction, or platform
decision. This is a specialized variant of `/issue` and should default to a
spec/design shape unless the user explicitly asks for an epic or an
implementation slice.

Use this prompt as `reduced-scope mode` when the target issue is already known
to be a shared design or specification issue. If the shape is still unclear,
start with `/issue`; if the work is actually an epic or one bounded follow-up
implementation step, use `/issue-epic` or `/issue-slice` instead.

## User Input

The user's message may include:
- A shared abstraction that multiple subsystems need
- A design gap between existing issues or workstreams
- A platform policy, ownership, or authority model to formalize
- Existing planning issues that need a tighter design layer
- A request to define concepts, rules, and follow-up implementation areas

---

## Bias

Bias heavily toward:
- Problem framing versus recommendation
- Explicit concept definition
- Ownership, invariants, and boundary rules
- Data model direction and policy principles when relevant
- Clear instructions for how multiple subsystems should use the model
- Follow-up implementation issue areas rather than direct coding tasks

Bias away from:
- Broad portfolio framing better suited to an epic
- API endpoint detail unless necessary to remove ambiguity
- File-level tasks and execution checklists
- Long sub-issue trees better suited to the epic layer

If the request is mostly a broad initiative, recommend `/issue-epic`.
If the request is already a bounded implementation step, recommend `/issue-slice`.

## Process

### 1. Resolve The Design Problem

Before drafting:

1. Read the directly relevant issues, docs, and examples named by the user.
2. State the design problem in one precise paragraph.
3. Separate current pain from recommended direction.
4. Identify the concepts, invariants, and relationships that need standardization.
5. Identify which subsystems are consumers of the design.
6. Capture GitHub metadata only when justified: issue type, labels, dependencies,
   parent/consumer issues, and follow-up implementation areas.

### 2. Shape The Spec

Use this default spec section set:

- Summary
- Problem
- Recommendation
- Core Concepts
- Rules or Principles
- How Subsystems Should Use The Model
- Acceptance Criteria
- Related Work

Add these only when they materially help the issue:

- Scope Decisions
- Product Model
- Ownership And Links
- Data Model Direction
- Authorization Principle
- Audit Principle
- Architecture Notes
- Out Of Scope For First Implementation

Do not emit empty headings. If a design issue is narrow, keep it narrow.

### 3. Spec Writing Rules

1. Start with a decisive title, usually `Spec: <shared abstraction or design>`.
2. Distinguish clearly between the problem statement and the recommendation.
3. Define terms before using them repeatedly.
4. Prefer one authoritative pattern over multiple vague options.
5. Call out what terms should not be overloaded.
6. Explain how edge cases and multi-dimensional contexts are represented.
7. Describe how downstream subsystems should consume the abstraction.
8. End with implementation follow-up areas rather than pretending the spec itself ships behavior.
9. Prefer a compact section set unless extra headings are needed to remove ambiguity.

### 4. Acceptance Criteria

Spec acceptance criteria should prove the design is precise enough for follow-up
implementation. Criteria should:

- Define the named concepts and relationships clearly
- Cover representative consumer subsystems or use cases
- Explain boundary cases or multi-dimensional context handling
- Identify required follow-up issues where implementation is intentionally deferred

### 5. Metadata Guidance

Prefer these metadata choices when supported by the source material:

- Issue type: `enhancement` or a repo-specific design/spec type if one exists
- Labels: `architecture`, `planning`, plus domain labels like `backend`, `frontend`,
  or `compliance`
- Dependencies: upstream epics, related specs, blocked implementation issues
- Sub-issues: only if the design clearly decomposes into distinct implementation tracks

---

## Output Format

```markdown
Title: Spec: <shared abstraction or design>

Suggested issue type: <issue type, if applicable>

Suggested labels:
- architecture
- planning
- <domain label>

Suggested dependencies:
- blocked by #<issue>
- blocks #<issue>

Body:
# Spec: <shared abstraction or design>

## Summary
<1-2 short paragraphs>

## Problem
<what is inconsistent, missing, or conflicting today>

## Recommendation
<the design direction>

## Core Concepts
<named concepts and definitions>

## Product Model
<include only when actors, scopes, or durable boundaries need naming>

## Ownership And Links
<authority boundaries and relationships>

## Rules or Principles
<governing rules>

## How Subsystems Should Use The Model
<consumer guidance>

## Data Model Direction
<include only when storage or schema direction removes ambiguity>

## Authorization Principle
<include only when permission rules are central to the design>

## Audit Principle
<include only when auditability is a first-class design rule>

## Architecture Notes
<include only when cross-subsystem constraints need to be called out>

## Acceptance Criteria
- [ ] <criterion 1>
- [ ] <criterion 2>

## Out Of Scope For First Implementation
<include only when explicit non-goals prevent scope drift>

## Related Work
- Parent/consumer: #<issue>
- Related: #<issue>
- Blocked by: #<issue>

Suggested follow-up issues:
- <implementation area 1>
- <implementation area 2>
- <implementation area 3>
```

## Execution Trace Contract

Canonical Prompt Identity: /issue-spec
Fallback Prompt Identity: issue-spec

- This prompt participates in the issue 18 first-rollout execution-trace contract.
- Supported boundary: this execution-trace contract is prompt-scoped. It applies only to this prompt-driven workflow and does not guarantee a global Markdown footer after arbitrary VS Code or editor actions outside a prompt workflow.
- End the final response with exactly one `## Execution Trace` section.
- Report the trace fields in this order: `Prompt`, `Primary Agent`, `Handoffs`, `Skills/Subagents`, `Output Status`.
- Use `/issue-spec` as `Prompt` when this response came from an actual `/issue-spec` invocation; use `issue-spec` only when the response is still part of the same `/issue-spec` prompt-driven workflow but the slash-command name is unavailable or ambiguous.
- Do not emit `## Captured Output` or `## Execution Trace` for plain follow-up turns or other non-prompt actions outside this prompt-driven workflow.
- Keep `Prompt` separate from `Primary Agent`.
- Include only the actual handoffs, skills, or subagents that materially influenced the run. Do not infer routing from available agents or tools. Report `None` when absent.
- Emit `## Captured Output` on every run. Preserve raw command or tool output there in fenced blocks when practical, use `No captured command or tool output was produced in this run.` when nothing was captured, and say explicitly when the output is truncated, redacted, or both.

## When Not To Use This Prompt

- The request is a broad initiative coordinating many workstreams -> use `/issue-epic`
- The request is already small enough to implement directly -> use `/issue-slice`
- The user needs design alternatives first -> use `/architect`