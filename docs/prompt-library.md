# Copilot Customization Reference

A detailed reference for this repository's GitHub Copilot customization assets: 36 production workflow prompts, 16 reusable custom agents, 2 repo-local skills, and workspace-wide instructions.

This file remains at `docs/prompt-library.md` for continuity, but it now documents the repository's broader customization model rather than prompts alone.

---

## Repository Customization Model

| Artifact | Canonical path | Purpose |
|----------|----------------|---------|
| Project-wide instructions | `.github/copilot-instructions.md` | Always-on repository standards that apply to most work |
| File-specific instructions | `.github/instructions/*.instructions.md` | Narrow, on-demand or file-matched guidance |
| Prompts | `.github/prompts/*.prompt.md` | User-facing task entrypoints |
| Custom agents | `.github/agents/*.agent.md` | Reusable specialist roles with explicit tool boundaries or handoffs |
| Skills | `.github/skills/<name>/SKILL.md` | Repeatable multi-step workflows with bundled reference assets |

For repo-local customization changes, start with `.github/skills/copilot-customization-maintainer/SKILL.md`. It is the repository's default maintainer workflow for choosing the right primitive, validating artifact structure, and checking linked documentation obligations.

For read-only reviews of the customization library itself, use `.github/skills/copilot-customization-audit/SKILL.md`. It audits structural drift, discovery gaps, linked-surface inconsistencies, and GitHub side-effect safety without mutating repository content.

## Generated Inventory

- `npm run build` regenerates `build/customization-inventory.json` as the repository's machine-readable customization inventory.
- `build/customization-inventory.json#terminalCallInventory` is the reviewed ownership boundary for repository-authored terminal guidance across the in-scope prompt, agent, skill, and material skill-reference surfaces.
- `surfaces` closes that boundary with `owned-template` or `explicit-none` coverage, `templates` preserves each authored shell fence or qualifying imperative inline command with trace and behavior metadata, and `linkedReferences` records the reviewed skill-reference edges that materially define executable workflow behavior.
- `npm test` requires `bash` on `PATH` because the validator uses `bash -n` for shell-syntax checks.
- `npm test` validates the authoritative source-owned templates behind that inventory, aggregates all detectable terminal-command validation failures in one run, and reports the owner surface, source path, heading, template identifier, and failure category for each failure; generated inventory output remains explanatory rather than becoming an independent validation owner.

---

## Prompt Invocation And Discovery

- Invoke workspace prompt files with `/prompt-name`, `Chat: Run Prompt`, or the prompt file editor play button.
- Workspace prompt discovery is limited to open workspace folders by default. Open the repository root, enable `chat.useCustomizationsInParentRepositories` for monorepo subfolders, or configure `chat.promptFilesLocations` if prompt files live elsewhere.
- Copy the full `.github/` customization surface when moving this library to another repository. Many prompt files reference custom agents in `.github/agents/` and are not standalone.
- To reuse prompts across repositories without copying workspace files each time, create user-scope prompt files and matching custom agents from the Agent Customizations editor.
- `file:path/to/prompt.prompt.md` adds a file reference to chat context; it does not execute a prompt file.
- This reference may mention prompt families by name, but the runnable chat syntax is `/prompt-name`.

---

## Workflow Overview

```
/constitution → /mvp → /spike → /architect → /spec-spec → /spec-clarify → /spec-checklist → /spec-plan → /spec-tasks → /spec-analyze → /spec-estimate → /spec-implement → /pre-push → /pr-review → /test-suite → /security-audit → merge
                                                                       ↓
                                                                 /refactor
Supporting: /backend-implementation · /debug · /docs · /frontend-implementation · /issue · /issue-epic · /issue-spec · /issue-slice · /migrate · /handoff · /incident · /perf · /api-design · /deploy · /release · /observability · /onboard · /spec-taskstoissues
```

`/spec-checklist` is shown in the mainline flow as the recommended spec-readiness pass after `/spec-clarify`, but it can still be rerun later for focused review.

## Reduced-Scope And Execution Defaults

- `Reduced-scope mode` is the shared umbrella term for the narrower path through a heavyweight prompt family. The full workflow remains available, but the narrower path should be explicit and discoverable.
- Legacy unprefixed SpecKit command aliases are unsupported for canonical guidance. Use only `/spec-spec`, `/spec-clarify`, `/spec-checklist`, `/spec-plan`, `/spec-tasks`, `/spec-analyze`, `/spec-estimate`, `/spec-implement`, and `/spec-taskstoissues`.
- Planning and operational prompts default to `preview/read-only` when the user does not explicitly ask for state-changing behavior.
- `Write-only` and `commit-producing` runs are explicit opt-ins. Writing files, creating local commits, and live GitHub mutations should never be implied by default.
- Branch switching is a separate side effect from writing or committing artifacts and always requires explicit user approval.

## Terminal And CLI Reliability

- Prefer workspace-native read and search tools for repository inspection.
   Reserve shell execution for workflows that truly require `git`, `gh`, `npm`,
   or another CLI.
- Treat each Git or GitHub CLI command as provisional until the expected
   repository, authentication, branch, PR, or target state is confirmed.
- Use pager-safe reads for large output: `GH_PAGER=cat` for `gh` reads and
   `git --no-pager` for Git reads.
- Any workflow that uses execute-capable tools should specify both the
   prerequisite checks and the post-command verification step instead of
   assuming success from intent.
- Prompt authors should avoid bare `[[ ... ]]` or similar silent shell
   assertions as postcondition guards under `set -e`; the prompt should show
   explicit failure messages that print the mismatched state before exiting.
- When a separator or literal starts with `-`, use `printf --` or
   `printf '%s\n'` instead of a leading-hyphen format string such as
   `printf '---\n'`.
- Git branch changes should confirm the resulting branch before file edits.
- Live GitHub mutations should verify auth, repository targeting, and the
   expected diff or target state before mutation, use explicit `-R <owner/repo>`
   scoping for live `gh` commands, then capture the created or updated object
   identifier or URL immediately after.
- Prompt authors should treat terminal errors, no-op output, and interactive
   prompts as blockers that stop dependent steps until they are resolved.

## Execution Trace Rollout

- Issue 18 first-rollout coverage includes `/spec-spec`, `/spec-clarify`, `/spec-plan`, `/spec-tasks`, `/spec-checklist`, `/spec-implement`, `/spec-analyze`, `/reviewer`, and `/pr-review`.
- Issue 19 full-rollout target expands execution traces to the remaining Strategy Architect, Docs Agent, Issue Author, Change Investigation, Operations Reliability, and specialist prompt families: `/backend-implementation`, `/frontend-implementation`, `/test-suite`, `/security-audit`, `/perf`, and `/pre-push`.
- In-scope runs finish with `## Captured Output` and `## Execution Trace` so raw evidence and routing details stay visible.
- `Execution Trace` reports canonical prompt identity separately from primary-agent routing and falls back to the prompt file stem only when the run is still prompt-driven and the slash-command name is unavailable or ambiguous.
- Plain follow-up turns or other non-prompt actions outside a prompt-driven workflow do not get the footer or reuse the prior prompt identity.
- `UI Testing Specialist` remains execution-layer-only within prompt-driven traces and never becomes a standalone prompt footer target.
- The current top-level rollout has no remaining justified exceptions. `UI Testing Specialist` is excluded from standalone prompt coverage because it is an execution-layer-only agent, not because the rollout is incomplete.
- Supported boundary: the execution-trace contract is prompt-scoped. It applies only to the in-scope prompt-driven workflows above and does not guarantee a global Markdown footer after arbitrary VS Code or editor actions outside a prompt workflow.

### Representative Example Reuse Matrix

| Prompt coverage | Representative example | Audit rationale |
|-----------------|------------------------|-----------------|
| `/architect`, `/spike`, `/api-design` | `examples/architect-example.md` | These Strategy Architect prompts share the same prompt-scoped boundary, footer shape, and primary-agent behavior. The reused example demonstrates trace structure only; prompt-specific feasibility or API-design instructions still live in the prompt files. |
| `/constitution`, `/docs`, `/handoff`, `/onboard` | `examples/constitution-example.md` | These Docs Agent prompts share the same prompt-versus-agent separation and no-output footer shape. The reused example does not replace prompt-specific writing, onboarding, or thread-boundary guidance. |
| `/incident`, `/deploy`, `/observability`, `/release` | `examples/incident-example.md` | These Operations Reliability prompts share the same trace structure and prompt-scoped boundary. Prompt-specific preview, rollout, deployment, and release mutation rules remain documented in their prompt files and are not inferred from the incident narrative. |
| `/refactor`, `/migrate` | `examples/refactor-example.md` | These Change Investigation prompts share the same diagnostic trace semantics. The reused example is limited to execution-trace behavior; migration-specific dependency and breaking-change guidance remains prompt-specific. |

Prompts with materially different reduced-scope or output semantics keep their own examples: `/spec-estimate`, `/issue-epic`, `/issue-spec`, `/issue-slice`, `/spec-taskstoissues`, and the routed specialist prompts with browser-validation handoffs.

## UI Testing Boundary

- General testing stays on `/test-suite` and `Test Engineer` for unit, integration, regression, error-path, boundary, and coverage work that does not require a real browser.
- Playwright-backed executable browser validation stays at the execution layer via `UI Testing Specialist`; existing testing, frontend implementation, and review workflows route to that agent when a real browser and evidence-rich validation are required.
- Human visual review remains a separate path for screenshot-driven, layout-driven, responsive, or UX-polish inspection without executable assertions.

## Agent Map & Handoffs

```mermaid
flowchart TB
   subgraph PromptFamilies["Prompt Families"]
      direction TB
      StrategyPrompts["/mvp<br/>/spike<br/>/architect<br/>/spec-estimate<br/>/api-design"]
      SpecPrompt["/spec-spec<br/>/spec-clarify<br/>/spec-plan<br/>/spec-tasks<br/>/spec-checklist"]
      DocsPrompts["/constitution<br/>/docs<br/>/handoff<br/>/onboard"]
      IssuePrompts["/issue<br/>/issue-epic<br/>/issue-spec<br/>/issue-slice<br/>/spec-taskstoissues"]
      ReviewPrompts["/reviewer<br/>/pr-review"]
      SecurityPrompt["/security-audit"]
      OpsPrompts["/deploy<br/>/observability<br/>/incident<br/>/release"]
      ChangePrompts["/debug<br/>/refactor<br/>/migrate"]
      PerfPrompt["/perf"]
      AnalyzePrompt["/spec-analyze"]
      ImplementPrompt["/spec-implement"]
      BackendPrompt["/backend-implementation"]
      FrontendPrompt["/frontend-implementation"]
      TestPrompt["/test-suite"]
      PrePushPrompt["/pre-push"]
   end

   subgraph Agents["Custom Agents"]
      direction TB
      StrategyAgent["Strategy Architect"]
      SpecPlanner["Spec Planner"]
      AnalyzeAgent["Artifact Analysis Agent"]
      IssueAuthor["Issue Author"]
      ReviewAgent["PR Review Agent"]
      SecurityAgent["Security Audit Agent"]
      DocsAgent["Docs Agent"]
      OpsAgent["Operations Reliability Agent"]
      ChangeAgent["Change Investigation Agent"]
      PerformanceAgent["Performance Engineer"]
      GeneralImpl["Implementation Engineer"]
      BackendImpl["Backend Implementation Engineer"]
      FrontendImpl["Frontend Implementation Engineer"]
      TestEng["Test Engineer"]
      UITest["UI Testing Specialist"]
      PrePush["Pre-Push Gate"]
   end

   StrategyPrompts --> StrategyAgent
   SpecPrompt --> SpecPlanner
   IssuePrompts --> IssueAuthor
   ReviewPrompts --> ReviewAgent
   SecurityPrompt --> SecurityAgent
   DocsPrompts --> DocsAgent
   OpsPrompts --> OpsAgent
   ChangePrompts --> ChangeAgent
   PerfPrompt --> PerformanceAgent
   AnalyzePrompt --> AnalyzeAgent
   ImplementPrompt --> GeneralImpl
   BackendPrompt --> BackendImpl
   FrontendPrompt --> FrontendImpl
   TestPrompt --> TestEng
   PrePushPrompt --> PrePush

   StrategyAgent --> SpecPlanner

   SpecPlanner --> GeneralImpl
   SpecPlanner --> BackendImpl
   SpecPlanner --> FrontendImpl
   SpecPlanner --> TestEng

   GeneralImpl --> BackendImpl
   GeneralImpl --> FrontendImpl
   GeneralImpl --> TestEng
   GeneralImpl --> UITest

   BackendImpl --> TestEng
   FrontendImpl --> TestEng
   FrontendImpl --> UITest
   TestEng --> UITest
   ReviewAgent --> UITest

   GeneralImpl --> PrePush
   BackendImpl --> PrePush
   FrontendImpl --> PrePush
   TestEng --> PrePush
   UITest --> FrontendImpl
   UITest --> PrePush
```

### Quick Reference — Which Prompt to Use

| Situation | Prompt |
|-----------|--------|
| Need to establish or amend project-wide engineering principles | `/constitution` |
| Broad requirements, unclear what to build first | `/mvp` |
| Need to investigate feasibility | `/spike` |
| Design decision to make | `/architect` |
| Starting new work or turning an existing issue into a saved feature spec, with preview/read-only as the default mode | `/spec-spec` |
| Need to reduce ambiguity in a saved spec before technical planning, with preview/read-only as the default mode | `/spec-clarify` |
| Turning a saved spec into a technical implementation approach, with preview/read-only as the default mode | `/spec-plan` |
| Turning a saved spec and plan into an execution checklist, with preview/read-only as the default mode | `/spec-tasks` |
| Need a spec-readiness checklist before planning, or a later focused quality checklist | `/spec-checklist` |
| Need a read-only consistency and coverage review before implementation | `/spec-analyze` |
| Need GitHub-native tracking from a saved task list, with preview/read-only dry-run as the default mode | `/spec-taskstoissues` |
| Need to execute approved cross-cutting work from saved planning artifacts | `/spec-implement` |
| Need to implement a bounded backend slice as reduced-scope mode | `/backend-implementation` |
| Need to implement a bounded frontend slice as reduced-scope mode | `/frontend-implementation` |
| Need to draft or decompose a GitHub issue when the target shape is still unclear | `/issue` |
| Need an umbrella initiative issue as reduced-scope mode | `/issue-epic` |
| Need a shared design/spec issue as reduced-scope mode | `/issue-spec` |
| Need a bounded implementation follow-up issue as reduced-scope mode | `/issue-slice` |
| Something broken | `/debug` |
| About to push | `/pre-push` |
| PR open and ready for the full workflow, with preview/read-only as the default mode | `/pr-review` |
| Reviewer flagged test gaps; route to `UI Testing Specialist` when real browser execution is required | `/test-suite` |
| Touching auth, payments, or PII | `/security-audit` |
| Code smells accumulating | `/refactor` |
| Need documentation, with reduced-scope mode for one bounded artifact | `/docs` |
| Upgrading a dependency | `/migrate` |
| Quick review on specific files as reduced-scope mode | `/reviewer` |
| Long conversation, thread boundary | `/handoff` |
| Production incident | `/incident` |
| Performance issues | `/perf` |
| Designing APIs | `/api-design` |
| Setting up CI/CD | `/deploy` |
| Ready to ship a version, with preview/read-only as the default mode | `/release` |
| Need monitoring and alerting, with preview/read-only as the default mode | `/observability` |
| Onboarding new team members | `/onboard` |
| Estimating effort | `/spec-estimate` |

---

## Contributors: Prompts, Custom Agents, Skills, And Instructions

Prompts are the user-facing entrypoints in chat. Keep them task-shaped, discoverable, and focused on one workflow.

Custom agents are the reusable specialists behind prompts. Add one when a workflow needs a stable persona, tighter tool boundaries, or context isolation that should not be repeated across multiple prompt files.

Skills are the right primitive when the repository needs a repeatable maintainer workflow that spans several customization artifact types and benefits from bundled references or supporting assets.

This repository currently uses two repo-local skills with different roles:

- `.github/skills/copilot-customization-maintainer/` for creating, updating, reviewing, fixing, and debugging customization artifacts
- `.github/skills/copilot-customization-audit/` for read-only audits of the customization library's structure, discovery, linked surfaces, and side-effect safety

Project-wide instructions belong in `.github/copilot-instructions.md` only when the rule applies to most repository work. File-specific instructions belong in `.github/instructions/` when the guidance is narrower than that.

Use these rules when extending the library:

- Start with a prompt in `.github/prompts/` when the workflow is a single slash-command task.
- Extract a custom agent in `.github/agents/` when several prompts share the same role or when the workflow needs stricter tools and boundaries.
- Add a skill in `.github/skills/` when the workflow is repeatable, multi-step, and needs bundled reference assets.
- Use `.github/copilot-instructions.md` for repository-wide rules only, not for detailed maintainer workflows.
- Use `.github/instructions/` for scoped guidance instead of overloading project-wide instructions.
- Prefer prompts as the UX layer and agents as the execution layer.
- Avoid creating one agent per prompt unless the workflow genuinely needs a distinct specialist.
- Start repo-local customization changes with `.github/skills/copilot-customization-maintainer/SKILL.md` so primitive choice and linked updates stay consistent.
- Start repo-local customization audits with `.github/skills/copilot-customization-audit/SKILL.md`, then route any repair work back through `.github/skills/copilot-customization-maintainer/SKILL.md`.

Current examples:

- `/mvp`, `/spike`, `/architect`, `/spec-estimate`, and `/api-design` are backed by the `strategy-architecture` custom agent in `.github/agents/strategy-architecture.agent.md`.
- `/spec-spec`, `/spec-clarify`, `/spec-plan`, `/spec-tasks`, and `/spec-checklist` are backed by the `spec-planner` custom agent in `.github/agents/spec-planner.agent.md`.
- `/spec-analyze` is backed by the `artifact-analysis` custom agent in `.github/agents/artifact-analysis.agent.md`.
- `/spec-implement` is backed by the `implementation` custom agent in `.github/agents/implementation.agent.md`.
- `/issue`, `/issue-epic`, `/issue-spec`, `/issue-slice`, and `/spec-taskstoissues` are backed by the `issue-author` custom agent in `.github/agents/issue-author.agent.md`.
- `/reviewer` and `/pr-review` are backed by the `review-specialist` custom agent in `.github/agents/review-specialist.agent.md`.
- `/security-audit` is backed by the `security-auditor` custom agent in `.github/agents/security-auditor.agent.md`.
- `/deploy`, `/observability`, `/incident`, and `/release` are backed by the `ops-reliability` custom agent in `.github/agents/ops-reliability.agent.md`.
- `/debug`, `/refactor`, and `/migrate` are backed by the `change-investigation` custom agent in `.github/agents/change-investigation.agent.md`.
- `/perf` is backed by the `performance-engineer` custom agent in `.github/agents/performance-engineer.agent.md`.
- `/constitution`, `/docs`, `/handoff`, and `/onboard` are backed by the `docs-specialist` custom agent in `.github/agents/docs-specialist.agent.md`.
- `/backend-implementation` is backed by the `backend-implementation` custom agent in `.github/agents/backend-implementation.agent.md`.
- `/frontend-implementation` is backed by the `frontend-implementation` custom agent in `.github/agents/frontend-implementation.agent.md`.
- `/test-suite` is backed by the `test-engineer` custom agent in `.github/agents/test-engineer.agent.md`.
- `UI Testing Specialist` in `.github/agents/ui-testing-specialist.agent.md` remains an execution-layer agent used by testing, frontend implementation, and review workflows when assertion-driven browser validation requires Playwright.
- `/pre-push` is backed by the `pre-push-gate` custom agent in `.github/agents/pre-push-gate.agent.md`.
- `.github/skills/copilot-customization-maintainer/` is the repo-local skill for creating, updating, reviewing, fixing, and debugging customization artifacts in this repository.
- `.github/skills/copilot-customization-audit/` is the repo-local skill for read-only audits of structural drift, discovery, linked-surface consistency, and GitHub side-effect safety.
- `.github/copilot-instructions.md` remains the single project-wide always-on instructions file for this repository.
- `Strategy Architect` can hand off approved scope, architecture, or API decisions to `Spec Planner` when the work is ready to become an implementation-ready technical spec.
- The workflow can hand off from `spec-planner` to `Implementation Engineer` for general execution, to `Backend Implementation Engineer` for backend-focused slices, to `Frontend Implementation Engineer` for frontend-focused slices, or to `Test Engineer` for test-focused slices.
- `Implementation Engineer` remains the general implementation fallback and can hand off backend-heavy work to `Backend Implementation Engineer`, frontend-heavy work to `Frontend Implementation Engineer`, or test-heavy work to `Test Engineer`.
- `Test Engineer`, `Frontend Implementation Engineer`, `Implementation Engineer`, and `PR Review Agent` can hand off assertion-driven browser validation to `UI Testing Specialist` without introducing a new top-level prompt family.
- `Backend Implementation Engineer` can hand off backend-specific testing work to `Test Engineer`.
- `Frontend Implementation Engineer` can hand off frontend-specific testing work to `Test Engineer`.
- `UI Testing Specialist` can hand findings back to `Frontend Implementation Engineer` when browser validation exposes a user-facing fix.
- All implementation and testing paths can hand off to `Pre-Push Gate` before code is pushed.

---

## Prompt Reference

### `/constitution` — Project Constitution

**When to use:** Before feature-level planning when the project still needs explicit engineering principles, quality rules, amendment policy, or governance updates.

**Typical inputs:** A set of desired principles, quality or compliance priorities, architecture guardrails, or a request to revise an existing project constitution.

**Process:**
1. **Load governance context** — Read the existing constitution when present, then inspect README, contributor guidance, and active instructions for verified project norms
2. **Version the governance change** — Start at `1.0.0` for a new constitution or choose a semantic version bump for amendments
3. **Draft durable principles** — Write 3-7 project-wide principles plus constraints, workflow gates, and governance rules
4. **Sync impact review** — Note which downstream workflows or planning surfaces depend on the constitution and record any follow-up
5. **Git workflow** — Write `.specify/memory/constitution.md` and make a local constitution-only commit

**Output:** A Spec Kit-like constitution saved at `.specify/memory/constitution.md` with a sync impact report, core principles, project constraints, workflow and quality gates, and governance metadata.

### `/mvp` — Minimum Viable Product Definition

**When to use:** Broad requirements, unclear what to build first, stakeholder wish list that needs ruthless scoping.

**Process:**
1. **Problem framing** — Target user, problem statement, job to be done, current alternatives, why now
2. **Riskiest assumption** — The one belief that must be true; evidence for/against; how the MVP tests it; kill criteria
3. **Feature triage** — MoSCoW classification (Must/Should/Could/Won’t) with explicit justification per feature
4. **Walking skeleton** — Thinnest end-to-end slice: user journey, technical slice, deliberately omitted items
5. **Scope boundaries** — In scope, out of scope with deferral triggers, accepted simplifications, hard constraints
6. **Success criteria** — One primary metric with target and timeframe, supporting signals, launch checklist
7. **Validation plan** — Feedback methods, decision framework (iterate/pivot/kill), iteration triggers
8. **Risk assessment** — MVP-specific risks with mitigations

**Principles:**
- Minimum means minimum — if you’re comfortable, you included too much
- Viable means viable — users must get real value, not a demo
- Ship to learn, not to launch — goal is validated learning
- One user, one problem, one metric

**Output:** Problem framing, riskiest assumption, MoSCoW feature table, walking skeleton, scope boundaries, success criteria, validation plan, risk assessment, recommended next steps for `/architect` and `/spec-spec`.

---

### `/spike` — Timeboxed Technical Investigation

**When to use:** Feasibility is unclear, evaluating a library, need to prototype before committing to a design.

**Process:**
1. **Define the question** — Specific, answerable question with timebox and success criteria
2. **Research** — Codebase analysis, documentation review, prior art
3. **Prototype** — Minimum throwaway code to test the hypothesis (if applicable)
4. **Evaluate** — Findings table with evidence, evaluation matrix or feasibility assessment
5. **Remaining unknowns** — What wasn’t resolved, risk level, how and when to resolve
6. **Recommend** — Go / No-Go / Go with caveats, confidence level, next steps

**Principles:**
- Timebox ruthlessly — a spike that takes a week is a project
- Evidence over opinion — show the proof
- Throwaway code is the point — don’t polish prototypes
- Negative results are valuable — "this won’t work" saves weeks

**Output:** Spike definition, findings with evidence, evaluation matrix, prototype results, remaining unknowns, go/no-go recommendation.

---

### `/architect` — Design Alternatives & ADRs

**When to use:** The "how" is unclear, or you're choosing between competing approaches.

**Process:**
1. **Understand context** — Read codebase, clarify requirements, identify decision drivers
2. **Generate 2–4 alternatives** — Each with architecture, data model, API surface, dependencies, implementation sketch
3. **Tradeoff analysis** — Compare across 11 dimensions: correctness, simplicity, performance, scalability, maintainability, testability, consistency, operational cost, failure modes, migration risk, time to implement
4. **Failure mode analysis** — For top 2 alternatives: cause, impact, detection, recovery, prevention
5. **Recommendation** — Chosen alternative with justification and conditions that would change the decision
6. **ADR** — Formal Architecture Decision Record for team documentation

**Output:** Context summary, alternatives with tradeoff matrix (++/+/~/−/−−), failure analysis table, recommendation, and ADR.

---

### `/spec-spec` — Feature Specification

**When to use:** First planning step for any non-trivial feature, bug fix, or issue that still needs clear user stories and functional requirements.

**Typical inputs:** A rough requirement, a bug report, an existing GitHub issue, or a design document.

**Process:**
1. **Requirements framing** — Clarify the user problem, scope boundaries, and non-goals
2. **User scenarios** — Write prioritized user stories and independent test criteria
3. **Requirements** — Capture implementation-neutral, testable requirements
4. **Success criteria** — Define measurable outcomes that show the feature is done
5. **Assumptions and open questions** — Separate accepted assumptions from unresolved product questions
6. **Execution mode** — Default to `preview/read-only`; use explicit `write-only` or `commit-producing` mode for saved edits
7. **Git workflow** — In write mode, create or reuse `spec/<issue-number>-<slug>` only after explicit branch approval, and make a local commit only in `commit-producing` mode

**Output:** A preview/read-only spec recommendation by default, or a Spec Kit-like `spec.md` saved at `specs/<issue-number>-<slug>/spec.md` when the user explicitly asked for a write-only or commit-producing run. If ambiguity remains, the next prompt should be `/spec-clarify`; otherwise proceed to `/spec-plan`.

### `/spec-clarify` — Structured Spec Refinement

**When to use:** After `/spec-spec`, when the saved feature spec still has ambiguity that would create planning or validation rework downstream.

**Typical inputs:** A saved `spec.md`, a feature directory under `specs/`, a focus area like security or UX, or additional functional detail the user wants encoded back into the spec.

**Process:**
1. **Load the saved spec** — Read the current `spec.md` and any focus areas the user named
2. **Scan for ambiguity** — Perform an internal coverage pass across scope, roles, flows, non-functional qualities, dependencies, edge cases, and terminology
3. **Ask targeted questions** — Build one clarification questionnaire with up to 5 accepted questions, collect answers in one consolidated response, and prioritize only clarifications that materially affect planning quality
4. **Execution mode** — Default to `preview/read-only`; use explicit `write-only` or `commit-producing` mode for saved clarification edits
5. **Write answers back into the spec** — In write mode, update the appropriate section in place and append the accepted answer under `## Clarifications`
6. **Validate consistency** — Remove contradictions, preserve section order, and recommend the next prompt based on remaining ambiguity

**Output:** A preview/read-only clarification pass by default, or an updated `spec.md` with accepted answers recorded under `## Clarifications` when the user explicitly asked for a write-only or commit-producing run.

### `/spec-plan` — Technical Implementation Plan

**When to use:** After `/spec-spec` and any needed `/spec-clarify`, when the saved feature spec is approved enough to translate into technical context, architecture, structure, and phases.

**Typical inputs:** A saved `spec.md`, the project constitution when present, plus any tech stack, platform, architecture, or operational constraints.

**Process:**
1. **Load the saved spec** — Read user stories, requirements, and success criteria
2. **Load the constitution when present** — Use `.specify/memory/constitution.md` as the authority for constitution checks and governance constraints
3. **Study repository context** — Inspect the likely touched modules, patterns, and dependencies
4. **Technical translation** — Fill technical context, constitution checks, and project structure
5. **Companion artifacts** — Create `research.md`, `data-model.md`, `contracts/`, and `quickstart.md` when the feature needs them
6. **Execution mode** — Default to `preview/read-only`; use explicit `write-only` or `commit-producing` mode for saved planning artifacts
7. **Phase planning** — Define implementation phases, notable risks, and complexity tradeoffs
8. **Git workflow** — In write mode, reuse the spec branch only after explicit branch approval, and make a local commit only in `commit-producing` mode

**Output:** A preview/read-only technical approach by default, or a Spec Kit-like `plan.md` saved at `specs/<issue-number>-<slug>/plan.md` with optional companion design artifacts like `research.md`, `data-model.md`, `contracts/`, and `quickstart.md` when the user explicitly asked for write-only or commit-producing output.

### `/spec-tasks` — Dependency-Ordered Task Breakdown

**When to use:** After `/spec-plan`, when the saved spec and saved plan are ready to become an executable checklist.

**Typical inputs:** A saved `spec.md`, a saved `plan.md`, optional companion design docs from `/spec-plan`, and optional preferences like test-first sequencing or MVP-first execution.

**Process:**
1. **Load planning artifacts** — Read `spec.md` for user stories, `plan.md` for structure and technical direction, and companion design docs when present
2. **Task derivation** — Generate setup, foundational, user-story, and polish tasks
3. **Dependency ordering** — Make dependencies explicit and mark safe parallel work with `[P]`
4. **Execution mode** — Default to `preview/read-only`; use explicit `write-only` or `commit-producing` mode for saved task updates
5. **Execution shaping** — Include exact file paths, story labels, and MVP-first sequencing guidance
6. **Git workflow** — In write mode, reuse the spec branch only after explicit branch approval, and make a local commit only in `commit-producing` mode

**Output:** A preview/read-only task recommendation by default, or a Spec Kit-like `tasks.md` saved at `specs/<issue-number>-<slug>/tasks.md` with user-story phases, dependencies, and parallelization guidance when the user explicitly asked for write-only or commit-producing output. The resulting task list should be ready for `/spec-analyze`, `/spec-estimate`, or `/spec-implement`.

**Scope notification:** If the saved planning artifacts exceed 500 total lines or 25 tasks, recommend dividing implementation into threads using `/handoff`.

### `/spec-checklist` — Feature-Scoped Quality Checklist

**When to use:** Recommended after `/spec-clarify` and before `/spec-plan` when you want a reusable spec-readiness checklist, or later after `/spec-plan` or `/spec-tasks` when you want a focused checklist for requirements quality, security review, UX review, rollout readiness, or another validation pass.

**Typical inputs:** A saved feature directory under `specs/`, an existing checklist path, an issue number, or a requested focus like `requirements`, `security`, `ux`, `rollout`, or `test-readiness`.

**Process:**
1. **Load feature context** — Read `spec.md` first, then `plan.md`, `tasks.md`, and the constitution when present
2. **Clarify checklist intent** — Ask only the smallest set of questions needed to shape the checklist meaningfully
3. **Write the checklist** — Save a checklist file under `checklists/` with concrete `CHK###` items grouped into feature-relevant categories
4. **Preserve state when updating** — Keep checked items that are still semantically valid and avoid duplicate files for the same focus area
5. **Report the right next step** — Recommend `/spec-plan`, `/spec-tasks`, `/spec-analyze`, or `/spec-implement` depending on where the checklist fits in the workflow

**Output:** A saved checklist under `specs/<issue-number>-<slug>/checklists/` plus a concise summary of purpose, focus, item count, and next prompt.

### `/spec-analyze` — Cross-Artifact Readiness Review

**When to use:** After `/spec-tasks`, when you want a read-only consistency and coverage review across the saved planning artifacts before implementation starts.

**Typical inputs:** A saved `tasks.md`, a feature directory under `specs/`, an issue number, or an analysis request focused on ambiguity, coverage, constitution alignment, or sequencing.

**Process:**
1. **Load analysis context** — Read `tasks.md` first, then `plan.md`, `spec.md`, the constitution when present, and any companion design docs that materially affect coverage
2. **Run detection passes** — Check for duplication, ambiguity, underspecification, constitution conflicts, coverage gaps, and inconsistency across artifacts
3. **Assign severity** — Prioritize blocking issues first so implementation readiness is obvious
4. **Stay read-only** — Report findings and remediation direction without editing files
5. **Recommend the next step** — Point the user to `/spec-clarify`, `/spec-plan`, `/spec-tasks`, `/spec-estimate`, or `/spec-implement` depending on the findings

**Output:** A compact report with a readiness verdict, severity-ordered findings, a coverage summary, and explicit next actions.

### `/spec-taskstoissues` — Task List To GitHub Issues

**When to use:** After `/spec-tasks`, when the saved task list is approved and you want repository issue tracking created directly from the task plan.

**Typical inputs:** A saved `tasks.md`, a feature directory under `specs/`, an issue number, or a request for preview/read-only dry-run mapping or live issue creation.

**Process:**
1. **Load the saved task context** — Read `tasks.md` first, then `spec.md` and `plan.md` when they exist
2. **Validate safety prerequisites** — Confirm `remote.origin.url` points at a GitHub repository, derive the target `owner/repo`, and verify that `gh` is installed and authenticated before any live-capable `gh` step
3. **Choose granularity** — Default to one issue per task unless the user explicitly wants story-level grouping
4. **Create or preview issues** — Default to preview/read-only dry-run output; in live mode keep duplicate checks and repository verification separate from creation, use explicit `-R <owner/repo>` scoping on every `gh` command, and capture each created issue number or URL immediately
5. **Report the mapping** — Return a task-to-issue summary, skipped items, and the next workflow step

**Output:** A preview/read-only dry-run mapping from task IDs to GitHub issues by default, or a live mapping only when the user explicitly asked for GitHub issue creation and the created issue identifiers were captured.

### `/spec-implement` — Generic Task Execution

**When to use:** After `/spec-tasks`, when you want the canonical phase-oriented execution entrypoint for approved cross-cutting work directly from the saved planning artifacts and keep task progress accurate in `tasks.md`.

**Typical inputs:** A saved `tasks.md`, a feature directory under `specs/`, an issue number, or a bounded execution request such as a phase, user story, task ID list, or MVP slice.

**Process:**
1. **Load execution context** — Read `tasks.md` first, then `plan.md`, `spec.md`, the constitution when present, and any companion design docs that sharpen the current slice
2. **Choose the execution slice** — Respect explicit scope from the user or, when none is provided, use the default phase loop to start at the next incomplete phase and continue phase by phase until all remaining phases complete or one blocks
3. **Implement with task discipline** — Follow dependency order, keep changes minimal, and update tests when required
4. **Track progress accurately** — Mark tasks complete in `tasks.md` only after the implementation and validation for that slice are genuinely done
5. **Validate as you go** — Run the narrowest useful validation after each meaningful step and stop cleanly on blockers

For preview/read-only behavior, report the next phase plan, expected validation checkpoints, and expected commit behavior without mutating files, Git state, or GitHub state. For blocked-phase reporting, return completed tasks, remaining tasks, and the stop reason when execution halts.

**Output:** Implemented scope summary, tasks completed or left open, changed surfaces, validation run, updated `tasks.md` path, and recommended next step. When explicitly bounded execution requests are clearly backend-only or frontend-only, route to reduced-scope mode via `/backend-implementation` or `/frontend-implementation`.

---

### `/backend-implementation` — Backend Slice Implementation

**When to use:** Reduced-scope mode for an approved backend slice such as an API, service, persistence, migration, auth, integration, or server-side business logic change.

**Process:**
1. **Confirm the slice** — Clarify the approved scope, backend outcome, and touched backend surfaces
2. **Read the controlling path** — Inspect the relevant handlers, services, repositories, schema, validation, auth, and nearby tests
3. **Implement the smallest correct change** — Preserve existing backend patterns while handling contracts, data integrity, and failure paths
4. **Update tests and docs when needed** — Add or refine focused coverage and adjust adjacent docs if behavior changes
5. **Validate the touched slice** — Run narrow tests, type checks, lint, build, or migration and contract verification

**Output:** Scope implemented, backend surfaces changed, validation run, and remaining risks or follow-ups.

---

### `/frontend-implementation` — Frontend Slice Implementation

**When to use:** Reduced-scope mode for an approved frontend slice such as a component, page, interaction, form, accessibility fix, or client-side state change.

**Process:**
1. **Confirm the slice** — Clarify the approved scope, user-visible outcome, and touched frontend surfaces
2. **Read the controlling path** — Inspect the relevant components, hooks, styles, state, and nearby tests
3. **Implement the smallest correct change** — Preserve existing UI patterns while handling user-visible states and accessibility
4. **Update tests and docs when needed** — Add or refine focused coverage and adjust adjacent docs if behavior changes
5. **Validate the touched slice** — Run narrow tests, type checks, lint, or build verification

**Output:** Scope implemented, frontend surfaces changed, validation run, and remaining risks or follow-ups.

---

### `/issue` — Structured GitHub Issue Authoring

**When to use:** Draft a new GitHub issue, decompose an epic into follow-up issues, or turn rough notes into a planning-quality issue body when the target issue shape is not yet clear.

**Process:**
1. **Gather context** — Read the directly relevant issues, specs, docs, and constraints named by the user
2. **Classify the issue** — Epic, spec/design issue, implementation slice, or migration/operational issue
3. **Choose the shape** — Select the right section set instead of forcing a generic template
4. **Write decisively** — Clear title, summary, problem/recommendation split where needed, explicit concepts and boundaries
5. **Make it reviewable** — Concrete acceptance criteria, related work, and suggested follow-up issue areas

**Output:** A preview/read-only GitHub-ready draft that uses the smallest correct section set for the chosen issue shape. Use reduced-scope mode via `/issue-epic`, `/issue-spec`, or `/issue-slice` when the target issue shape is already known.

**GitHub-native intake and PR paths:** This repository's GitHub issue chooser keeps two lean manual issue forms: [`.github/ISSUE_TEMPLATE/01-report.yml`](../.github/ISSUE_TEMPLATE/01-report.yml) for broken, missing, unclear, conflicting, or unsafe customization reports and [`.github/ISSUE_TEMPLATE/02-change-request.yml`](../.github/ISSUE_TEMPLATE/02-change-request.yml) for bounded change requests. Use the chooser links or this prompt family when the work is broader planning, design, decomposition, or approved-task conversion, and use `/spec-taskstoissues` when a saved `tasks.md` should become tracked GitHub issues. For pull requests, contributors can inspect [`.github/PULL_REQUEST_TEMPLATE/01-documentation-planning.md`](../.github/PULL_REQUEST_TEMPLATE/01-documentation-planning.md) and [`.github/PULL_REQUEST_TEMPLATE/02-implementation.md`](../.github/PULL_REQUEST_TEMPLATE/02-implementation.md), then start from the [repository compare page](https://github.com/C3Idea/copilot-agents/compare) and append `?expand=1&template=01-documentation-planning.md` or `?expand=1&template=02-implementation.md` after selecting branches.

---

### `/issue-epic` — Epic-Biased Issue Authoring

**When to use:** Reduced-scope mode for writing an umbrella issue for a broad initiative that will decompose into multiple design and implementation issues.

**Bias:** Scope decisions, domain model, operating rules, audit/policy boundaries, out-of-scope lines, GitHub sub-issues, and dependency planning.

**Output:** Epic-shaped issue draft with milestone/project suggestions, sub-issue candidates, planning-grade acceptance criteria, and only the headings needed to make the epic reviewable.

---

### `/issue-spec` — Spec-Biased Issue Authoring

**When to use:** Reduced-scope mode for writing a design issue for a shared abstraction, platform model, or subsystem contract that multiple follow-up issues will consume.

**Bias:** Problem vs recommendation split, named concepts, invariants, ownership rules, subsystem guidance, and implementation follow-up areas.

**Output:** Spec-shaped issue draft with concept definitions, principles, related consumer issues, and design-grade acceptance criteria without carrying epic-only headings.

---

### `/issue-slice` — Implementation-Slice Issue Authoring

**When to use:** Reduced-scope mode for writing a small, executable follow-up issue beneath an epic or spec.

**Bias:** Smallest shippable change, explicit dependencies, local risks, affected surfaces, and narrow, testable acceptance criteria.

**Output:** Follow-up issue draft focused on one implementation slice, what it depends on, what it changes, and what it intentionally leaves out, using a compact section set.

---

### `/debug` — Root-Cause Analysis

**When to use:** Something is broken and the cause is unclear.

**Process:**
1. **Characterize** — Expected vs actual behavior, when it started, what changed, reproducibility
2. **Reproduce** — Run failing test/command, minimize reproduction
3. **Isolate** — Binary search (git bisect), data flow trace, divide and conquer
4. **Diagnose** — Identify root cause type: logic, state, type, integration, or configuration error
5. **Fix** — Write regression test first, then apply minimal surgical fix
6. **Document** — Root cause, fix, related risks, prevention strategies

**Principles:**
- Observe before theorizing
- One variable at a time
- Trust nothing — verify assumptions
- Simplest explanation usually right

**Output:** Problem statement, reproduction steps, root cause diagnosis, regression test, fix, related occurrence check, prevention notes.

---

### `/pr-review` — Full PR Review with Fix Loop

**When to use:** PR is open and ready for comprehensive review, and you need the full workflow beyond `/reviewer` reduced-scope mode.

**Severity classification:**
| Code | Severity | Examples |
|------|----------|----------|
| C | Critical | Data loss, broken CI, logic errors defeating the fix |
| S | Security | Unsafe patterns, secrets exposure, supply chain |
| M | Major | Bugs, DRY violations, test gaps |
| m | Minor | Style, naming, small inconsistencies |
| D | Documentation | Stale references, inaccurate docs |

**Process:**
1. **Validate** — `gh` CLI authenticated, open PR exists, and any terminal preflight uses pager-safe `gh` reads plus separator-safe shell output
2. **Gather scope** — Changed files, full diff, PR description
3. **Three review passes:**
   - Pass 1 — **Security:** Auth, injection, secrets, data protection, API security
   - Pass 2 — **Code Quality:** Correctness, types, errors, performance, consistency
   - Pass 3 — **Documentation:** Accuracy, completeness, structure
4. **Expand and aggregate** — Treat prior unresolved Copilot threads as additive input, not the review boundary, and run focused same-pattern sweeps for repeated issues in sibling files or related code paths before deduplicating, sorting by severity, building the overlap graph, and generating up to 3 fix suggestions per finding
5. **Execution mode** — Default to preview/read-only findings in chat; post or mutate PR state only when live review mode is explicitly requested
6. **Post audit record** — In live review mode, post one enriched PR review comment and treat it as the canonical review record for the rest of the fix loop
7. **Interview** — For each cluster: Fix / Acknowledge / Defer
8. **Execute fixes** — One local commit per cluster in live or explicitly requested write-only fix mode
9. **Post-fix test gate and reassess** — Run tests, diagnose failures, and check for collateral fixes or regressions before continuing
10. **Push and verify** — In live review mode, push fix commits to the resolved upstream branch, confirm the remote branch matches local `HEAD`, capture one immediate PR-facing head check, and defer any fresh Copilot review request until that state catches up
11. **Post fix summary** — Post a separate addressed-fixes summary comment without rewriting the canonical audit record
12. **Finalize** — Resolve addressed Copilot threads with directly parsed GraphQL responses, optionally request a fresh Copilot review, and mark ready; leave PR body unchanged unless explicitly asked to rewrite it

**Flags:** `--auto-fix`, `--interactive` (default), `--dry-run`, `--plan-only`, `--no-fix`, `--no-ready`, `--skip-copilot`, `--pr <N>`

**Output:** Severity-classified findings with fix suggestions, clustering analysis, action plan, and either a preview/read-only chat result or an updated PR when live review mode was explicitly requested.

---

### `/reviewer` — Quick Ad-Hoc Code Review

**When to use:** Reduced-scope mode for a quick focused review on specific files or changes without the full PR workflow.

**9 mandatory review categories:**
1. **Correctness** — Logic errors, edge cases, null handling, race conditions, resource leaks
2. **Type Safety** — No `any`, correct generics, complete interfaces, null safety
3. **Security** — Auth/authz, injection, output protection, API security (with severity guide: Critical → Low)
4. **Error Handling** — All fallible ops handled, meaningful messages, proper propagation, cleanup
5. **UI & Accessibility** — Semantic HTML, ARIA, keyboard nav, focus management, color contrast (4.5:1), touch targets (44×44px)
6. **Performance** — Algorithm efficiency, N+1 queries, allocations, indexes, async blocking
7. **Code Quality** — Naming, single responsibility, abstraction, DRY, no dead code
8. **Consistency** — Project conventions, naming patterns, file organization, API design
9. **Documentation** — Accuracy (examples work), clarity, completeness, structure

**Output format:**
- **Critical Issues** (must fix) — Security, a11y blockers, logic errors, data corruption
- **Warnings** (should fix) — Performance, maintainability, inconsistencies
- **Suggestions** (consider) — Style, alternatives, enhancements
- **What Was Done Well**

Each finding includes: file:line, code snippet, issue, impact, recommended fix with example code.

---

### `/test-suite` — Comprehensive Test Generation

**When to use:** Generate tests for new code, or fill coverage gaps flagged by `/reviewer` / `/pr-review`.

**Test categories (by priority):**
| Priority | Category | Description |
|----------|----------|-------------|
| Must have | Happy path | Normal behavior with valid inputs |
| Must have | Edge cases | Boundaries, empty, single-element |
| Must have | Error paths | Invalid input, failures, timeouts, permissions |
| Must have | Boundary conditions | Min/max, overflow, length limits |
| Should have | State transitions | Before/after, concurrent modifications |
| Should have | Integration | Component interactions, API contracts, DB |
| When applicable | Regression | Bugs fixed — prevent reintroduction |

**Process:**
1. **Analyze** — Read source, identify framework, find existing patterns, check coverage
2. **Design test plan** — Arrange-Act-Assert for each test
3. **Write tests** — One assertion concept per test, descriptive names, independent, deterministic, fast
4. **Verify** — Run tests, verify they fail correctly without implementation, check for test smells

**Mock guidance:**
- **Mock:** External APIs, databases (unit tests), file system, time, randomness, env vars
- **Don't mock:** Unit under test, pure functions, value objects, simple transformations

**Output:** Test plan summary, runnable test files, coverage assessment, test run results.

---

### `/security-audit` — Deep Threat Modeling

**When to use:** Sensitive changes (auth, payments, PII), pre-release hardening.

**7 audit phases:**
1. **Asset Inventory** — PII, credentials, tokens, API keys; classify by confidentiality/integrity/availability
2. **Attack Surface Mapping** — External (HTTP, WebSocket, GraphQL, CLI, file uploads) and internal (DB queries, inter-service, deserialization, templates) entry points
3. **STRIDE Threat Modeling** — Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege; produce threat matrix
4. **Dependency Audit** — CVE scan (`npm audit`, `pip audit`, `cargo audit`), lock file integrity, typosquatting, unmaintained packages
5. **Secrets Scan** — Hardcoded creds, `.env` files, private keys, Base64 secrets, connection strings, CI/Docker configs
6. **Auth Deep Dive** — Password hashing, session tokens, OAuth/OIDC, JWT, RBAC/ABAC, IDOR prevention
7. **Infrastructure & Config** — CORS, CSP, HSTS, cookie flags, TLS, DB security, error exposure, log injection

**Output:** Executive summary, STRIDE threat matrix, findings by severity (Critical → Informational) with CWE/CVE references and proof of concept, dependency report, prioritized recommendations, compliance notes (OWASP Top 10, SOC 2, ISO 27001).

---

### `/pre-push` — Fast Validation Gate

**When to use:** Before pushing to remote. Fast, non-interactive sanity check.

**Checks (in order):**
| # | Check | Severity | Description |
|---|-------|----------|-------------|
| 1 | Merge conflicts | Blocker | `<<<<<<<` / `=======` / `>>>>>>>` markers |
| 2 | Secrets scan | Blocker | password, api_key, token, private_key patterns |
| 3 | Debug statements | Warning | console.log, debugger, print, binding.pry, dbg! |
| 4 | TODO/FIXME | Warning | In newly added lines only |
| 5 | Lint & type check | Per config | Configured commands |
| 6 | Build verification | Blocker | If configured |
| 7 | Test suite | Per config | Configured commands |
| 8 | File hygiene | Warning | Large files (>1MB), binaries, whitespace |

In this repository, use `npm run validate` as the canonical gate for checks 5-7.
Only rerun `npm run lint`, `npm test`, or `npm run build` when you need to
isolate which phase failed. When `npm test` fails because of terminal-command
validation, expect one aggregated owner-trace report rather than a first-failure-only message.

**Flags:** `--staged` (default), `--branch`, `--all`, `--fix` (auto-fix where possible)

**Output:** Summary table with pass/fail/warn per check, blocker details, `READY TO PUSH` or `BLOCKED` verdict.

---

### `/refactor` — Behavior-Preserving Refactoring

**When to use:** Code smells accumulating, maintainability declining.

**Non-negotiable rules:**
1. Behavior must be preserved
2. Tests pass before AND after each change
3. One transformation at a time
4. Reversible
5. No scope creep

**Code smells detected (with thresholds):**
| Smell | Threshold | Transformation |
|-------|-----------|----------------|
| Long function | >50 lines or >3 nesting | Extract Method |
| God class | >300 lines or >5 methods | Extract Class/Module |
| DRY violation | 3+ occurrences | Extract Shared Function |
| Deep nesting | >3 levels | Guard Clauses |
| Primitive obsession | — | Introduce Value Object |
| Feature envy | >50% external refs | Move Method |
| Long parameter list | >4 params | Introduce Parameter Object |
| Data clumps | 3+ fields in 3+ places | Extract Data Class |
| Inappropriate coupling | — | Introduce Interface |

**Process:**
1. **Safety net** — Run tests, record baseline, write characterization tests if needed
2. **Analyze** — Identify smells with locations and severity
3. **Propose** — Numbered transformations for user approval
4. **Execute** — One at a time: apply, test immediately, commit
5. **Verify** — Full suite, lint, type check, before/after metrics

**Output:** Smell analysis, proposed transformations, execution log, summary with metrics comparison table.

---

### `/docs` — Documentation Generation

**When to use:** Need READMEs, API references, changelogs, or migration guides. Use reduced-scope mode when one bounded documentation artifact is enough.

**Document types:**
- **README** — Features, quick start, configuration, API reference, development, contributing, license
- **API Reference** — Signatures, parameters table, returns, throws, examples, notes
- **Changelog** — Keep a Changelog format, derived from git history (Added, Changed, Fixed, Removed, Security)
- **Migration Guide** — Breaking changes with before/after code, migration steps, automation availability
- **ADR** — Architecture Decision Records

**Principles:**
- **Accuracy** — Every example runs, every command is copy-pasteable, claims match source
- **Clarity** — One idea per paragraph, define terms, active voice, progressive disclosure
- **Completeness** — Every public API documented, error cases, prerequisites, limitations
- **Maintainability** — Don't repeat source, consistent terminology, link not duplicate

**Verification:** Cross-reference against source, test code examples, check links, read as newcomer.

---

### `/migrate` — Dependency Upgrades & Migrations

**When to use:** Upgrading dependencies or migrating frameworks.

**Process:**
1. **Assess** — Inventory current versions, verify clean baseline, record metrics, check lock file
2. **Research** — Read changelog, identify breaking changes (API removals, behavior changes, type changes), check for codemods, detect transitive conflicts
3. **Plan** — Order by risk (high first), one logical change per step, present for approval
4. **Execute** — Apply change, verify immediately (type check + tests), commit atomically
5. **Handle transitive conflicts** — Upgrade conflicting dep, find alternative, or override (last resort, documented)
6. **Full verification** — Clean install, all checkpoints, baseline comparison, runtime checks

**Principles:** One dependency at a time (major), tests are source of truth, read changelog don't guess, commit atomically, document overrides.

**Output:** Migration summary table, breaking changes resolved, deprecations addressed, verification status, known risks, rollback instructions.

---

### `/handoff` — Thread Boundary Checkpoints

**When to use:** Long conversation, completing a phase, context degradation detected.

**Recommended thread boundaries (by functional milestone):**
1. **Thread 1:** Specification & Foundation — spec review, data models, migrations, repository layer
2. **Thread 2:** Core Implementation — business logic, service layer, handler registration
3. **Thread 3:** Integration & Operations — workflow integration, status tracking, error handling
4. **Thread 4:** Polish & Validation — CLI refinements, tests, documentation

**Output format:**
```
## Thread Handoff: [Feature Name] - [Phase Complete]

### Completed         — commits with descriptions
### Key Decisions     — decision: rationale
### Deferred/Open     — item: reason deferred
### Current State     — branch, tests, build status
### Next Thread Scope — phase tasks, primary goal, prerequisites, known risks
```

---

### `/incident` — Incident Response & Postmortem

**When to use:** Production incident — service degradation, errors spiking, data issues.

**Process:**
1. **Triage** — SEV classification (SEV1–SEV4), blast radius analysis (users, services, data, revenue affected)
2. **Investigate** — Log analysis, recent deployments, dependency status, error patterns
3. **Respond** — Choose action: rollback, hotfix, mitigate (feature flag/rate limit/failover)
4. **Verify** — Confirm resolution with metrics and monitoring
5. **Postmortem** — Timeline, root cause (5 Whys), contributing factors, follow-up actions with owners and deadlines

**Output:** SEV classification, blast radius table, response action with verification, postmortem document, follow-up action items.

---

### `/perf` — Performance Profiling & Optimization

**When to use:** Performance regression, latency targets not met, resource consumption too high.

**Process:**
1. **Baseline** — Measure current performance (latency, throughput, memory, CPU)
2. **Profile** — CPU profiling, memory allocation analysis, I/O wait identification
3. **Categorize** — Classify bottlenecks across 10 categories: algorithmic, I/O, memory, network, database, serialization, lock contention, GC pressure, cold start, resource leaks
4. **Optimize** — Apply targeted fixes with before/after measurements
5. **Verify** — Confirm improvement with benchmarks, check for regressions

**Output:** Baseline measurements, flame graph analysis, bottleneck classification, optimization patches with benchmarks, regression check results.

---

### `/api-design` — API Design & Schema Generation

**When to use:** Designing new API endpoints, standardizing existing APIs, generating OpenAPI/GraphQL schemas.

**Process:**
1. **Resource modeling** — Identify resources, relationships, and operations
2. **Endpoint specification** — URL patterns, HTTP methods, request/response shapes
3. **Error contracts** — Consistent error response format with error codes
4. **Pagination** — Offset or cursor-based pagination strategy
5. **Versioning** — URL path, header, or content negotiation strategy
6. **Schema generation** — OpenAPI 3.x or GraphQL SDL output

**Output:** Resource model, endpoint specifications, error contract, pagination design, versioning strategy, generated schema.

---

### `/deploy` — CI/CD Pipeline & Deployment Strategy

**When to use:** Setting up CI/CD, choosing deployment strategy, configuring environments.

**Process:**
1. **Environment strategy** — Define environments (dev, staging, production) with promotion criteria
2. **Pipeline stages** — 5 stages: validate (lint/typecheck), test, build, security scan, deploy
3. **Deployment strategy** — Choose: rolling, blue-green, canary, or feature flags
4. **Health checks** — Readiness/liveness probes, smoke tests, rollback triggers
5. **Rollback procedures** — Automated and manual rollback paths

**Output:** Pipeline configuration, environment matrix, deployment strategy with health checks, rollback runbook.

---

### `/release` — Release Management & Go/No-Go

**When to use:** Preparing to ship a version, cutting a release, or planning a rollout. Default to preview/read-only unless live release action is explicitly requested.

**Process:**
1. **Release assessment** — What’s changed since last release, release type classification
2. **Version decision** — Semver analysis: breaking changes, new features, bug fixes, security patches
3. **Changelog generation** — Keep a Changelog format from conventional commits
4. **Go/no-go checklist** — Code quality, security, compatibility, documentation, operational readiness
5. **Rollout plan** — Staged rollout (dogfood → canary → percentage ramp → full), rollback triggers
6. **Release execution** — In live-action mode, step-by-step procedure: branch, tag, deploy, verify
7. **Stakeholder communication** — Internal and external release notes
8. **Post-release verification** — Health checks, error rates, smoke tests, sign-off

**Principles:**
- Releases should be boring — if it’s exciting, the process needs work
- Small and frequent beats large and rare
- Automate everything except the go/no-go decision
- Rollback is always an option

**Output:** A preview/read-only release assessment and artifacts by default, or live release execution guidance when the user explicitly requested release mutations. Use reduced-scope mode when a single release artifact is enough.

---

### `/observability` — Monitoring, Alerting & SLOs

**When to use:** Launching a new service, improving production visibility, defining SLOs, or fixing alert fatigue. Default to preview/read-only unless live observability changes are explicitly requested.

**Process:**
1. **Understand the system** — Architecture, dependencies, critical paths, failure modes
2. **Define SLIs** — The four golden signals: latency, traffic, errors, saturation
3. **Define SLOs** — Targets, windows, error budget policy
4. **Design metrics** — Application and infrastructure metrics with types, labels, naming conventions
5. **Structured logging** — JSON format, required fields, level guidelines, what not to log
6. **Distributed tracing** — Propagation, sampling strategy, span definitions
7. **Alerting rules** — Conditions, durations, severity routing, runbook links
8. **Dashboards** — Service overview and debugging dashboard specifications

**Principles:**
- Observe from the user’s perspective
- Alerts are for humans — if a machine should react, use automation
- High cardinality kills — be deliberate with labels
- Error budgets create alignment

**Output:** A preview/read-only observability strategy by default, or live-action observability guidance only when the user explicitly requested operational mutations. Use reduced-scope mode when one observability artifact is enough.

---

### `/onboard` — Onboarding Guide Generation

**When to use:** New team member joining, codebase walkthrough needed, ramp-up materials requested.

**Process:**
1. **Analyze codebase** — Project identity, directory structure, entry points, dependencies, architecture pattern
2. **Identify key abstractions** — Domain models, core services, data flow, key patterns
3. **Map developer workflow** — Setup, dev loop, testing, debugging, deployment, code review
4. **Produce guide** — Progressive disclosure: Day 1 (quick start) → Week 1 (architecture) → Weeks 2-4 (deep dives)
5. **Generate diagrams** — Component, sequence, ER, and deployment diagrams

**Output:** Progressive onboarding guide, architecture diagrams, glossary, common tasks cookbook, helpful links.

---

### `/spec-estimate` — Complexity Estimation & Sizing

**When to use:** After `/spec-tasks` to validate sizing from the saved planning artifacts under `specs/<issue-number>-<slug>/`, before committing to deadlines, evaluating feasibility.

**Process:**
1. **Understand the work** — Read `tasks.md` first, then `plan.md`, `spec.md`, and any companion design docs, study affected code, map dependencies, identify unknowns
2. **Score complexity** — 10 dimensions: code volume, files touched, dependency depth, data model changes, API surface, test complexity, domain knowledge, regression risk, review complexity, unknowns
3. **Flag hidden complexity** — Integration risks, data risks, scope risks, technical risks
4. **Produce estimates** — Confidence-ranged table (best/likely/worst) with phase totals
5. **Recommendations** — Tasks to break down, spikes needed, parallelization opportunities, suggested reordering

**Output:** Complexity scores (S/M/L/XL), hidden complexity flags, confidence-ranged estimates, risk assessment, and parallelization analysis derived from the saved planning artifacts or provided task breakdown.

---

## Workspace Quality Standards

All prompts operate under the workspace quality bar defined in `copilot-instructions.md`:

| Standard | Requirement |
|----------|-------------|
| Correctness | Readability and maintainability over brevity |
| Error handling | Every fallible operation has explicit handling with context |
| Security | All input untrusted, no string-concatenated queries, no hardcoded secrets, OWASP compliance |
| Types | Full type system usage, no `any`, no untyped parameters |
| Tests | Cover happy paths, edge cases, and error paths |
| Code hygiene | No commented-out code, debug statements, or TODOs without linked issues |
| Functions | Max 50 lines, max 3 nesting levels, single responsibility |
| DRY | Abstract after 3 occurrences, not before |
| Commits | Atomic, conventional format (`feat:`, `fix:`, `refactor:`, etc.) |

### Conversation Scope Management

| Metric | Warning Threshold | Action |
|--------|-------------------|--------|
| Tasks in scope | > 25 | Suggest dividing by phase |
| Phases in scope | > 3 | Suggest thread per 2–3 phases |
| Spec complexity | > 500 total lines across the saved planning artifacts | Suggest phased implementation |
| Conversation turns | > 30 substantive | Suggest checkpoint & new thread |
| Files modified | > 20 in session | Commit checkpoint, suggest new thread |
