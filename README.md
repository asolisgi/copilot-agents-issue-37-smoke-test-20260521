# Copilot Agents

A production-grade GitHub Copilot customization library and workspace configuration. Provides 36 workflow prompts, 16 reusable custom agents, and 2 repo-local skills for maintaining and auditing the repository's own customization layer, plus workspace-wide quality standards enforced on every interaction.

## What's Included

```
.github/
├── agents/
│   ├── strategy-architecture.agent.md     # Shared planning and design specialist
│   ├── spec-planner.agent.md              # Feature specification, planning, and task breakdown specialist
│   ├── artifact-analysis.agent.md         # Read-only saved artifact consistency and coverage specialist
│   ├── implementation.agent.md            # General implementation fallback
│   ├── backend-implementation.agent.md    # Backend delivery specialist
│   ├── frontend-implementation.agent.md   # Frontend delivery specialist
│   ├── test-engineer.agent.md             # Testing specialist
│   ├── ui-testing-specialist.agent.md     # Playwright-backed browser validation specialist
│   ├── pre-push-gate.agent.md             # Push-readiness validation gate
│   ├── issue-author.agent.md              # GitHub issue authoring specialist
│   ├── review-specialist.agent.md         # Code and PR review specialist
│   ├── docs-specialist.agent.md           # Docs, handoff, and onboarding specialist
│   ├── security-auditor.agent.md          # Threat-modeling and audit specialist
│   ├── ops-reliability.agent.md           # Deploy, incident, release, observability specialist
│   ├── change-investigation.agent.md      # Debug, refactor, and migration specialist
│   └── performance-engineer.agent.md      # Profiling and optimization specialist
├── skills/
│   ├── copilot-customization-maintainer/
│   │   ├── SKILL.md                       # Repo-local customization maintainer workflow
│   │   └── references/                    # Primitive selection, contracts, linked update rules
│   └── copilot-customization-audit/
│       ├── SKILL.md                       # Repo-local customization audit workflow
│       └── references/                    # Scope, linkage, structure, discovery, and safety checks
├── copilot-instructions.md                # Workspace quality bar & coding standards
└── prompts/
    ├── constitution.prompt.md              # Project constitution and governance setup
    ├── mvp.prompt.md                      # Minimum viable product definition
    ├── spike.prompt.md                    # Timeboxed technical investigation
    ├── architect.prompt.md                # Design alternatives & ADRs
    ├── spec-spec.prompt.md                # Feature specifications
    ├── spec-clarify.prompt.md             # Structured refinement of saved specs
    ├── spec-plan.prompt.md                # Technical implementation plans + companion design docs
    ├── spec-tasks.prompt.md               # Dependency-ordered task breakdowns
    ├── spec-checklist.prompt.md           # Feature-scoped quality checklists
    ├── spec-analyze.prompt.md             # Read-only cross-artifact consistency analysis
    ├── spec-implement.prompt.md           # Generic execution from saved planning artifacts
    ├── spec-taskstoissues.prompt.md       # Convert tasks.md into GitHub issues
    ├── backend-implementation.prompt.md   # Bounded backend implementation slices
    ├── frontend-implementation.prompt.md  # Bounded frontend implementation slices
    ├── issue.prompt.md                    # Standard GitHub issue drafting
    ├── issue-epic.prompt.md               # Epic-shaped issue drafting
    ├── issue-spec.prompt.md               # Design/spec issue drafting
    ├── issue-slice.prompt.md              # Implementation follow-up issue drafting
    ├── spec-estimate.prompt.md            # Complexity estimation & sizing
    ├── debug.prompt.md                    # Root-cause analysis
    ├── reviewer.prompt.md                 # Quick ad-hoc code review
    ├── pr-review.prompt.md                # Full PR review with fix loop
    ├── test-suite.prompt.md               # Comprehensive test generation
    ├── security-audit.prompt.md           # Deep threat modeling (STRIDE)
    ├── pre-push.prompt.md                 # Fast validation gate
    ├── refactor.prompt.md                 # Behavior-preserving refactoring
    ├── docs.prompt.md                     # Documentation generation
    ├── migrate.prompt.md                  # Dependency upgrades & migrations
    ├── handoff.prompt.md                  # Thread boundary checkpoints
    ├── incident.prompt.md                 # Incident response & postmortem
    ├── perf.prompt.md                     # Performance profiling & optimization
    ├── api-design.prompt.md               # API design & schema generation
    ├── deploy.prompt.md                   # CI/CD pipeline & deployment strategy
    ├── release.prompt.md                  # Release management & go/no-go
    ├── observability.prompt.md            # Monitoring, alerting & SLOs
    └── onboard.prompt.md                  # Onboarding guide generation
docs/
└── prompt-library.md             # Detailed customization and prompt reference
examples/
├── constitution-example.md       # Sample: project constitution and governance rules
├── customization-audit-example.md # Sample: repo-local customization audit workflow
├── customization-maintainer-example.md # Sample: repo-local customization maintenance workflow
├── architect-example.md          # Sample: caching strategy ADR
├── spec-spec-example.md          # Sample: notification preferences spec
├── spec-clarify-example.md       # Sample: clarification pass that updates spec.md
├── spec-plan-example.md          # Sample: notification preferences implementation plan
├── spec-tasks-example.md         # Sample: notification preferences task breakdown
├── spec-checklist-example.md     # Sample: feature-scoped requirements checklist
├── spec-analyze-example.md       # Sample: cross-artifact readiness analysis
├── spec-implement-example.md     # Sample: implementation execution from tasks.md
├── issue-example.md              # Sample: standard GitHub issue draft
├── issue-epic-example.md         # Sample: epic-shaped issue draft
├── issue-spec-example.md         # Sample: design/spec issue draft
├── issue-slice-example.md        # Sample: bounded implementation issue draft
├── spec-taskstoissues-example.md # Sample: task-to-GitHub-issue mapping
├── spec-estimate-example.md      # Sample: complexity estimation
├── incident-example.md           # Sample: API latency spike response
├── pr-review-example.md          # Sample: PR review with findings
├── mvp-example.md                # Sample: SaaS invoicing MVP scope
├── debug-example.md              # Sample: notification emails not sending
├── security-audit-example.md     # Sample: auth module audit (11 findings)
├── test-suite-example.md         # Sample: notification preferences (24 tests)
└── refactor-example.md           # Sample: notification dispatcher refactor
.specify/
└── memory/
    └── constitution.md           # Project constitution generated by /constitution
specs/
└── <issue-number>-<slug>/
    ├── spec.md                   # Saved requirements artifact from /spec-spec
    ├── plan.md                   # Saved technical plan from /spec-plan
    ├── research.md               # Optional tradeoff and decision record from /spec-plan
    ├── data-model.md             # Optional data design artifact from /spec-plan
    ├── quickstart.md             # Optional validation walkthrough from /spec-plan
    ├── contracts/                # Optional interface contracts from /spec-plan
    └── tasks.md                  # Saved execution task list from /spec-tasks
CHANGELOG.md                      # Version history
CONTRIBUTING.md                   # How to add/modify customization artifacts
LICENSE                           # MIT
```

## Usage

1. Copy the full `.github/` folder into your repository; do not copy only `.github/prompts/`, because many prompt files reference custom agents and skills.
2. Open the repository root in VS Code with GitHub Copilot enabled.
3. Use `/prompt-name` in Copilot Chat, run `Chat: Run Prompt`, or use the prompt file editor play button to invoke prompt workflows.
4. If you open only a subfolder in a monorepo, enable `chat.useCustomizationsInParentRepositories` so VS Code can discover prompt files and agents from the parent repository root.
5. Use `/copilot-customization-maintainer` when creating or updating repo-local prompts, agents, skills, or instructions.
6. Use `/copilot-customization-audit` when you want a read-only audit of structural drift, discovery issues, linked-surface inconsistencies, or GitHub side-effect safety gaps.
7. Use `/constitution` to create or update `.specify/memory/constitution.md` with project principles and governance rules.
8. Use `/spec-spec` to draft or save `spec.md` under `specs/<issue-number>-<slug>/`; it defaults to preview/read-only and only writes or commits when explicitly requested, with branch switching requiring separate approval.
9. Use `/spec-clarify` to tighten the saved `spec.md` before planning when ambiguity remains; it defaults to preview/read-only and only saves clarification updates when explicitly requested.
10. Use `/spec-checklist` as the recommended spec-readiness checkpoint after `/spec-clarify` and before `/spec-plan`, or later when you want a focused checklist for requirements, security, UX, rollout, or test readiness.
11. Use `/spec-plan` to draft or save `plan.md` and any needed `research.md`, `data-model.md`, `contracts/`, or `quickstart.md` from the saved `spec.md`; it defaults to preview/read-only and only writes or commits when explicitly requested.
12. Use `/spec-tasks` to draft or save `tasks.md` from the saved `spec.md` and `plan.md`; it defaults to preview/read-only and only writes or commits when explicitly requested.
13. Use `/spec-analyze` to perform a read-only consistency and coverage pass across `spec.md`, `plan.md`, and `tasks.md`.
14. Use `/spec-estimate` to size work from the saved planning artifacts or an inline task breakdown.
15. Use `/spec-taskstoissues` when you want GitHub-native issue tracking generated from `tasks.md`; it defaults to preview/read-only dry-run output unless live issue creation is explicitly requested.
16. Use `/spec-implement` as the canonical phase-oriented execution entrypoint for cross-cutting approved work. Its default phase loop starts at the next incomplete phase and continues phase by phase until all remaining phases complete or one blocks. For preview/read-only behavior, it should report the next phase plan, expected validation checkpoints, and expected commit behavior without mutating files, Git state, or GitHub state. For blocked-phase reporting, it should summarize completed tasks, remaining tasks, and the stop reason. Use `/backend-implementation` or `/frontend-implementation` as reduced-scope mode for explicitly bounded execution requests when the slice is clearly one-sided.

### Using In Another Project

- Workspace prompt discovery is scoped to the open workspace folder by default. Open the repository root, enable `chat.useCustomizationsInParentRepositories` for monorepo subfolders, or add extra paths via `chat.promptFilesLocations`.
- To reuse the library across unrelated repositories without copying workspace files each time, create user-scope prompt files and matching custom agents from the Agent Customizations editor.
- `file:path/to/prompt.prompt.md` adds the file as chat context; it does not execute the prompt file.
- Later sections in this README may refer to prompt families with historical `#name` labels for continuity, but the runnable chat syntax in VS Code is `/name`.

### Reduced-Scope And Execution Defaults

- `Reduced-scope mode` is the shared umbrella term for the narrower path through a heavyweight prompt family. The full workflow remains available, but the narrower path should be explicit and discoverable.
- Legacy unprefixed SpecKit command aliases are unsupported for canonical guidance. Use only `/spec-spec`, `/spec-clarify`, `/spec-checklist`, `/spec-plan`, `/spec-tasks`, `/spec-analyze`, `/spec-estimate`, `/spec-implement`, and `/spec-taskstoissues`.
- Migration details for the naming cutover, including prompt and example filename renames, are tracked in `CHANGELOG.md` under `Unreleased`.
- Planning and operational prompts default to `preview/read-only` when the user does not explicitly request state-changing behavior.
- `Write-only` and `commit-producing` runs are explicit opt-ins. Writing files, creating local commits, and live GitHub mutations should never be implied by default.
- Branch switching is a separate side effect from writing or committing artifacts and always requires explicit user approval.

### Terminal And CLI Reliability

- Prefer workspace-native read and search tools for repository inspection. Reserve shell execution for workflows that truly require `git`, `gh`, `npm`, or another CLI.
- Treat each Git or GitHub CLI command as provisional until the expected branch, repository, authentication, or target state is confirmed.
- Use pager-safe reads for large output: `GH_PAGER=cat` for `gh` reads and `git --no-pager` for Git reads.
- Avoid bare `[[ ... ]]` or similar silent assertions under `set -e`; print failing state explicitly, and use `printf --` or `printf '%s\n'` when the format string would otherwise begin with `-`.
- Live GitHub mutations require explicit user intent, explicit `-R <owner/repo>` scoping, target-state verification before mutation, and immediate capture of the created or updated identifier or URL.

### Execution Trace Rollout

- Issue 18 first-rollout coverage includes `/spec-spec`, `/spec-clarify`, `/spec-plan`, `/spec-tasks`, `/spec-checklist`, `/spec-implement`, `/spec-analyze`, `/reviewer`, and `/pr-review`.
- Issue 19 full-rollout target expands execution traces to the remaining Strategy Architect, Docs Agent, Issue Author, Change Investigation, Operations Reliability, and specialist prompt families: `/backend-implementation`, `/frontend-implementation`, `/test-suite`, `/security-audit`, `/perf`, and `/pre-push`.
- In-scope runs finish with `## Captured Output` and `## Execution Trace` so raw evidence and routing details stay visible.
- `Execution Trace` reports canonical prompt identity separately from primary-agent routing and falls back to the prompt file stem only when the run is still prompt-driven and the slash-command name is unavailable or ambiguous.
- Plain follow-up turns or other non-prompt actions outside a prompt-driven workflow do not get the footer or reuse the prior prompt identity.
- `UI Testing Specialist` remains execution-layer-only within prompt-driven traces and never becomes a standalone prompt footer target.
- The current top-level rollout has no remaining justified exceptions. `UI Testing Specialist` is excluded from standalone prompt coverage because it is an execution-layer-only agent, not because the rollout is incomplete.
- Supported boundary: the execution-trace contract is prompt-scoped. It applies only to the in-scope prompt-driven workflows above and does not guarantee a global Markdown footer after arbitrary VS Code or editor actions outside a prompt workflow.

#### Representative Example Reuse Matrix

| Prompt coverage | Representative example | Audit rationale |
|-----------------|------------------------|-----------------|
| `/architect`, `/spike`, `/api-design` | `examples/architect-example.md` | These Strategy Architect prompts share the same prompt-scoped boundary, footer shape, and primary-agent behavior. The reused example demonstrates trace structure only; prompt-specific feasibility or API-design instructions still live in the prompt files. |
| `/constitution`, `/docs`, `/handoff`, `/onboard` | `examples/constitution-example.md` | These Docs Agent prompts share the same prompt-versus-agent separation and no-output footer shape. The reused example does not replace prompt-specific writing, onboarding, or thread-boundary guidance. |
| `/incident`, `/deploy`, `/observability`, `/release` | `examples/incident-example.md` | These Operations Reliability prompts share the same trace structure and prompt-scoped boundary. Prompt-specific preview, rollout, deployment, and release mutation rules remain documented in their prompt files and are not inferred from the incident narrative. |
| `/refactor`, `/migrate` | `examples/refactor-example.md` | These Change Investigation prompts share the same diagnostic trace semantics. The reused example is limited to execution-trace behavior; migration-specific dependency and breaking-change guidance remains prompt-specific. |

Prompts with materially different reduced-scope or output semantics keep their own examples: `/spec-estimate`, `/issue-epic`, `/issue-spec`, `/issue-slice`, `/spec-taskstoissues`, and the routed specialist prompts with browser-validation handoffs.

### UI Testing Boundary

- `/test-suite` remains the general testing entrypoint for unit, integration, regression, error-path, boundary, and coverage work that does not require a real browser.
- `UI Testing Specialist` remains an execution-layer custom agent, not a new top-level prompt family. Existing testing, frontend implementation, and review workflows route to it when assertion-driven browser validation requires Playwright.
- Human visual review remains separate for screenshot-driven, layout-driven, responsive, or UX-polish inspection without executable assertions.

## Validation

This repository is documentation-first, so the local checks validate markdown
quality and customization wiring rather than compiling an application binary.

Ensure `bash` is available on `PATH` before running `npm test`; the terminal
template validator shells out to `bash -n` for syntax checks.

1. Install the local tooling with `npm install`.
2. Run `npm run lint` to lint the markdown surfaces.
3. Run `npm test` to validate prompt-to-agent bindings, custom-agent handoffs,
    skill folder/frontmatter identity, README inventory counts, and
    authoritative source-owned terminal command templates. Terminal command
    validation aggregates all detectable failures in one run and reports the
    owner surface, source path, heading, template identifier, and failure
    category for each broken template.
4. Run `npm run build` to generate `build/customization-inventory.json`, a
    machine-readable inventory of prompts, agents, skills, and the additive
    `terminalCallInventory` section.
5. Run `npm run validate` for the full local gate before review or push.
6. Pull requests run the same `npm run validate` command in GitHub Actions so
   local and CI gates stay aligned.

`build/customization-inventory.json#terminalCallInventory` is the reviewed
ownership boundary for repository-authored terminal guidance across the in-scope
prompt, agent, skill, and material skill-reference surfaces. Each surface
resolves to owned templates or explicit-none coverage, and each owned template
preserves its authored fence or inline form plus trace heading and behavior
class for downstream validation and hardening work. `npm test` validates the
authoritative source-owned templates that produce those records; the generated
JSON artifact remains a machine-readable explanation of that boundary rather
than an independent validation owner.

### Repository Customization Model

- Prompts live in `.github/prompts/` and stay user-facing and task-shaped.
- Custom agents live in `.github/agents/` and own reusable roles, tool boundaries, and handoffs.
- Repo-local skills live in `.github/skills/` and package repeatable multi-step workflows with bundled references.
- `/copilot-customization-maintainer` is the edit path for repo-local customization changes.
- `/copilot-customization-audit` is the read-only review path for structural, discovery, linkage, and side-effect safety audits.
- Project-wide instructions live in `.github/copilot-instructions.md` and should stay minimal.
- File-specific instructions live in `.github/instructions/` when a narrow, scoped rule is better than a project-wide one.

### Workflow

```
/constitution → /mvp → /spike → /architect → /spec-spec → /spec-clarify → /spec-checklist → /spec-plan → /spec-tasks → /spec-analyze → /spec-estimate → /spec-implement → /pre-push → /pr-review → /test-suite → /security-audit → merge
```

`/spec-checklist` is shown in the mainline flow as the recommended spec-readiness pass after `/spec-clarify`, but it can still be rerun later for focused review.

Supporting prompts available at any point: `/backend-implementation`, `/debug`, `/docs`, `/frontend-implementation`, `/issue`, `/issue-epic`, `/issue-spec`, `/issue-slice`, `/migrate`, `/reviewer`, `/refactor`, `/handoff`, `/incident`, `/perf`, `/api-design`, `/deploy`, `/release`, `/observability`, `/onboard`, `/spec-taskstoissues`.

### Agent Map & Handoffs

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

### Prompt Quick Reference

| Prompt | Use When |
|--------|----------|
| `/constitution` | Establish or amend project-wide principles, quality rules, and governance before feature planning |
| `/mvp` | Broad requirements — feature triage, walking skeleton, success criteria |
| `/spike` | Feasibility unclear — timeboxed investigation with go/no-go |
| `/architect` | Design decision to make — evaluate alternatives, produce ADRs |
| `/spec-spec` | Starting new work or planning from an existing issue — preview/read-only by default, with explicit write-only or commit-producing runs to save `spec.md` |
| `/spec-clarify` | De-risk ambiguity in a saved spec — preview/read-only by default, with explicit write-only or commit-producing updates to `spec.md` |
| `/spec-plan` | Turn a saved spec into a technical implementation plan — preview/read-only by default, with explicit write-only or commit-producing plan updates |
| `/spec-tasks` | Turn a saved spec and plan into a dependency-ordered task list — preview/read-only by default, with explicit write-only or commit-producing task updates |
| `/spec-checklist` | Validate a saved spec with a feature-scoped checklist before `/spec-plan`, or create later focused quality checklists under `specs/<issue-number>-<slug>/checklists/` |
| `/spec-analyze` | Run a read-only consistency and coverage review across saved planning artifacts before implementation |
| `/spec-taskstoissues` | Convert a saved `tasks.md` into GitHub issues — preview/read-only dry-run by default, live creation only on explicit request |
| `/spec-implement` | Canonical phase-oriented execution entrypoint for approved cross-cutting work; the default phase loop resumes at the next incomplete phase, while explicitly bounded execution requests can still route to backend or frontend reduced-scope mode |
| `/backend-implementation` | Reduced-scope mode for an approved backend slice — APIs, services, persistence, auth, integrations |
| `/frontend-implementation` | Reduced-scope mode for an approved frontend slice — components, client state, accessibility, responsive behavior |
| `/issue` | Draft or decompose a GitHub issue when the target shape is still unclear; route to epic/spec/slice prompts as reduced-scope mode when it is known |
| `/issue-epic` | Reduced-scope mode for writing an umbrella initiative — epic-shaped issue with scope boundaries and sub-issues |
| `/issue-spec` | Reduced-scope mode for writing a design issue — shared abstraction, invariants, subsystem guidance |
| `/issue-slice` | Reduced-scope mode for writing an executable follow-up — smallest implementation slice with concrete acceptance criteria |
| `/spec-estimate` | Sizing work — confidence-ranged estimates from saved planning artifacts or an inline task breakdown |
| `/debug` | Something broken — structured reproduce → isolate → diagnose → fix |
| `/reviewer` | Reduced-scope mode for a quick review on specific files — 9-category checklist |
| `/pr-review` | Full PR workflow — preview/read-only by default, with live GitHub posting and fix-loop steps only on explicit request |
| `/test-suite` | Coverage gaps — generate tests for happy paths, edges, errors, boundaries, and route to `UI Testing Specialist` when real browser execution is required |
| `/security-audit` | Touching auth, payments, PII — 7-phase STRIDE threat modeling |
| `/pre-push` | About to push — secrets, debug stmts, conflicts, lint, build, tests |
| `/refactor` | Code smells — behavior-preserving transformations with test verification |
| `/docs` | Need documentation — full documentation workflow, with reduced-scope mode for one bounded documentation artifact |
| `/migrate` | Upgrading dependencies — breaking change resolution, transitive conflicts |
| `/handoff` | Long conversation — checkpoint context for a fresh thread |
| `/incident` | Production incident — triage, blast radius, hotfix, postmortem |
| `/perf` | Performance issues — profiling, bottleneck categorization, optimization |
| `/api-design` | Designing APIs — resource modeling, error contracts, schema generation |
| `/deploy` | CI/CD setup — pipeline stages, deployment strategies, rollback procedures |
| `/release` | Shipping a version — preview/read-only by default, with reduced-scope mode for one release artifact and live release actions only on explicit request |
| `/observability` | Monitoring & alerting — preview/read-only by default, with reduced-scope mode for one observability artifact |
| `/onboard` | Onboarding — architecture walkthrough, guided ramp-up, glossary |

### GitHub-Native Intake And PR Paths

- GitHub issue intake now includes [`.github/ISSUE_TEMPLATE/01-report.yml`](.github/ISSUE_TEMPLATE/01-report.yml) for broken, missing, unclear, conflicting, or unsafe customization reports and [`.github/ISSUE_TEMPLATE/02-change-request.yml`](.github/ISSUE_TEMPLATE/02-change-request.yml) for bounded change requests. Blank issues remain enabled as an escape hatch.
- Use the chooser's prompt-routing links or the existing prompt family for broader work: `/issue`, `/issue-epic`, `/issue-spec`, `/issue-slice`, and `/spec-taskstoissues` remain the supported paths for broader planning, design, decomposition, or approved task conversion.
- Pull request templates live at [`.github/PULL_REQUEST_TEMPLATE/01-documentation-planning.md`](.github/PULL_REQUEST_TEMPLATE/01-documentation-planning.md) and [`.github/PULL_REQUEST_TEMPLATE/02-implementation.md`](.github/PULL_REQUEST_TEMPLATE/02-implementation.md). GitHub does not show a PR chooser automatically, so start from the [repository compare page](https://github.com/C3Idea/copilot-agents/compare), select your branches, then append `?expand=1&template=01-documentation-planning.md` or `?expand=1&template=02-implementation.md`.

## Quality Standards

The workspace instructions (`copilot-instructions.md`) enforce these standards on every Copilot interaction:

- **Error handling** — Every fallible operation has explicit handling with context
- **Security** — All input untrusted, parameterized queries, no hardcoded secrets, OWASP compliance
- **Types** — Full type system usage, no `any`, no untyped parameters
- **Tests** — Happy paths, edge cases, and error paths covered
- **Functions** — Max 50 lines, max 3 nesting levels, single responsibility
- **Commits** — Atomic, conventional format (`feat:`, `fix:`, `refactor:`, etc.)

## Documentation

- [Repo-local Maintainer Skill](.github/skills/copilot-customization-maintainer/SKILL.md) — default workflow for repo-local customization maintenance
- [Prompt Library Reference](docs/prompt-library.md) — detailed customization reference for prompts, agents, skills, and instructions
- [Examples](examples/) — sample outputs showing what each prompt produces
- Project constitution artifact — `.specify/memory/constitution.md` generated by `/constitution` in consuming repositories
- [Saved Specs](specs/) — repository-backed planning artifacts generated or refined by `/spec-spec`, `/spec-clarify`, `/spec-plan`, and `/spec-tasks`
- [Contributing](CONTRIBUTING.md) — how to add or modify customization artifacts
- [Changelog](CHANGELOG.md) — version history

## License

MIT
