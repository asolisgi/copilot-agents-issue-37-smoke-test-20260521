# Contributing

Thanks for your interest in improving the Copilot Agents customization library.

## How to Contribute

### Start With The Right Repo-Local Skill

1. Use `/copilot-customization-maintainer` or read `.github/skills/copilot-customization-maintainer/SKILL.md` when the work is creating, updating, reviewing, fixing, or debugging repo-local prompts, custom agents, skills, or instructions.
2. Use `/copilot-customization-audit` or read `.github/skills/copilot-customization-audit/SKILL.md` when the work is a read-only review of structural drift, discovery gaps, linked-surface inconsistencies, or GitHub side-effect safety.
3. Route repairs from the audit workflow back through `/copilot-customization-maintainer` instead of turning the audit itself into a mutating workflow.
4. Prefer extending an existing artifact before creating a new one.
5. Keep `.github/copilot-instructions.md` minimal and project-wide. Do not move detailed maintainer or audit workflow guidance there unless the rule truly applies to most repository work.

### Choose The Right Artifact

| Artifact | Canonical path | Use it when |
|----------|----------------|-------------|
| Prompt | `.github/prompts/<name>.prompt.md` | The change is a single user-facing task entrypoint |
| Custom agent | `.github/agents/<name>.agent.md` | Several prompts need one shared role, tool boundary, or handoff pattern |
| Skill | `.github/skills/<name>/SKILL.md` | The workflow is repeatable, multi-step, and benefits from bundled references |
| Project-wide instructions | `.github/copilot-instructions.md` | The rule applies across most repository work |
| File-specific instructions | `.github/instructions/<name>.instructions.md` | The guidance is scoped to a file pattern or a narrow task area |

### Create Or Update A Customization Artifact

1. Update the owning artifact at its canonical path.
2. Follow the existing structure of that artifact type and keep the change scoped to one workflow or rule boundary.
3. Review linked repository surfaces and update them when needed:
    - `README.md` when the public catalog, top-level tree, or supported artifact types change
    - `docs/prompt-library.md` when detailed behavior, primitive relationships, or maintainer guidance changes
    - `CONTRIBUTING.md` when contributor workflow or validation expectations change
    - `examples/` when contributors need a representative worked example for a new workflow or decision pattern
4. Validate naming, path, description quality, and frontmatter before calling the change ready for review.

### Run Repository Checks

This repository uses npm scripts for local validation even though the source is
mostly markdown customization artifacts.

1. Run `npm install` once to install the local tooling.
2. Run `npm run lint` to lint markdown files.
3. Run `npm test` to validate prompt bindings, custom-agent handoffs, skill
    naming/frontmatter identity, and the README inventory counts.
4. Run `npm run build` to generate `build/customization-inventory.json` when
    you want a machine-readable inventory of the current customization library.
5. Run `npm run validate` before review or push when you want the full local
    gate.
6. Pull requests run the same `npm run validate` command in GitHub Actions, so
   local and remote gates stay aligned.

### Artifact-Specific Notes

- Prompts should stay single-purpose and discoverable.
- Prompt `agent:` values may resolve by the backing agent file stem or the agent display name, but prefer the display name from `.github/agents/*.agent.md` to avoid editor warnings.
- Custom agent handoff `agent:` values should use the target agent display name, not the file stem.
- Skills must live at `.github/skills/<name>/SKILL.md`, and the folder name must match the skill frontmatter `name` exactly.
- Repo-local audit workflows should remain read-only by default and should recommend follow-up repairs through the maintainer skill.
- File-specific instructions should use a clear "Use when..." description and only use `applyTo` when file matching is really needed.
- This repository uses `.github/copilot-instructions.md` as its single project-wide instructions file. Do not add a parallel `AGENTS.md` for the same purpose.

### Terminal And CLI Reliability

- Prefer `read` and `search` tools over shell commands for repository
    inspection. Reach for execute-capable tools only when the workflow actually
    needs `git`, `gh`, or another CLI.
- When a prompt or agent uses execute-capable tools, specify the prerequisite
    checks, the expected post-command verification, and the stop condition for
    terminal errors, no-op output, auth failures, or interactive prompts.
- Branch-creating or branch-switching workflows should confirm the resulting
    branch before editing files.
- Live GitHub mutations should verify auth and repository targeting before the
    mutation, then capture the created or updated object identifier or URL right
    after the command returns.

### Running `/constitution`, `/spec-spec`, `/spec-clarify`, `/spec-checklist`, `/spec-plan`, `/spec-tasks`, `/spec-analyze`, `/spec-estimate`, `/spec-taskstoissues`, And `/spec-implement`

Workspace prompt files are invoked via `/prompt-name`, `Chat: Run Prompt`, or the prompt file editor play button. When testing this library in another repository, copy the full `.github/` customization surface so prompt `agent:` references still resolve. `file:path/to/prompt.prompt.md` attaches a file to chat context; it does not execute the prompt.

1. Use `/constitution` to create or update `.specify/memory/constitution.md` before feature planning when project-wide governance needs to be established or amended.
2. Use `/spec-spec` in `preview/read-only` mode by default to frame the saved feature spec; use explicit `write-only` or `commit-producing` mode to create or update `specs/<issue-number>-<slug>/spec.md`.
3. Use `/spec-clarify` in `preview/read-only` mode by default to tighten the saved `spec.md`; use explicit `write-only` or `commit-producing` mode to save accepted clarification changes.
4. Use `/spec-checklist` as the recommended spec-readiness checkpoint after `/spec-clarify` and before `/spec-plan`, or later when you want a focused checklist under `specs/<issue-number>-<slug>/checklists/` for requirements, security, UX, rollout, or test readiness.
5. Use `/spec-plan` in `preview/read-only` mode by default to shape the technical approach; use explicit `write-only` or `commit-producing` mode to create or update `specs/<issue-number>-<slug>/plan.md` and any needed companion design artifacts.
6. Use `/spec-tasks` in `preview/read-only` mode by default to shape the execution checklist; use explicit `write-only` or `commit-producing` mode to create or update `specs/<issue-number>-<slug>/tasks.md`.
7. Use `/spec-analyze` to perform a read-only consistency and coverage pass on `spec.md`, `plan.md`, and `tasks.md` before implementation when you want a readiness check.
8. Use `/spec-estimate` against the saved planning artifacts by providing the feature directory, any artifact path, the issue number, or the issue URL.
9. Use `/spec-taskstoissues` in preview/read-only dry-run mode by default and only create tracked GitHub issues after verifying the repository remote, GitHub CLI access, and explicit user intent for live issue creation.
10. Use `/spec-implement` as the general execution entrypoint for cross-cutting approved slices and route to `/backend-implementation` or `/frontend-implementation` as reduced-scope mode when the work is clearly one-sided.
11. Branch switching is a separate side effect from writing or committing artifacts and always requires explicit user approval.
12. After a planning prompt runs in `commit-producing` mode, stage only the planning artifact(s) that changed and make the requested local commit.
13. If multiple saved planning artifact directories exist and the user says only "the spec" or "the plan", ask which feature to use instead of guessing.
14. Treat saved planning artifacts as planning artifacts; changing the workflow does not implement the feature described by the saved files until an implementation prompt runs.

### Quality Checklist

Before submitting, verify:

- [ ] Artifact follows the existing file convention for its type and lives at the canonical path
- [ ] When the artifact type uses `description`, it is a single, clear sentence
- [ ] Frontmatter is valid for the chosen artifact type and uses quotes where YAML would otherwise be ambiguous
- [ ] Prompt `agent:` values or custom agent handoff names use the correct identifiers when applicable
- [ ] `npm run validate` passes for the current repository state after the change
- [ ] Linked repository surfaces were reviewed and updated when needed (`README.md`, `docs/prompt-library.md`, `CONTRIBUTING.md`, `examples/`)
- [ ] Read-only audit workflows keep findings and recommended repairs separate
- [ ] No placeholder text or TODOs remain

### Prompt Design Principles

- **Prescriptive over descriptive** — tell the agent what to do step by step, don't just describe the goal.
- **Structured output** — define exact tables, formats, and sections the agent should produce.
- **Progressive disclosure** — start with the most important step, add detail as needed.
- **Tool-aware** — reference specific tools and commands the agent can run.
- **Self-contained** — each prompt works independently without requiring other prompts (though they can reference each other).

## Commit Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(prompts): add /prompt-name workflow for <purpose>
fix(pr-review): correct <behavior> in /prompt-name
docs(spec): define <planning outcome> for issue <number>
docs(plan): refine <technical decision> for issue <number>
docs(tasks): break down <execution outcome> for issue <number>
refactor(prompt-name): simplify <workflow step>
```

Prefer outcome-driven subjects over mechanical ones like `docs: update plan for
issue 14`. The subject should tell a reviewer what changed, decided, or became
possible after the commit.

## File Structure

```
.github/
├── agents/
│   └── <name>.agent.md           # Backing custom agents when prompts share roles
├── instructions/
│   └── <name>.instructions.md    # File-specific guidance for narrow scopes
├── skills/
│   └── <name>/
│       └── SKILL.md              # Repo-local multi-step workflows with references
├── copilot-instructions.md       # Workspace standards + prompt registry
└── prompts/
    └── <name>.prompt.md          # Individual prompt files
docs/
└── prompt-library.md             # Detailed customization reference
examples/
└── <name>-example.md             # Sample outputs for prompts and other worked examples
.specify/
└── memory/
    └── constitution.md           # Project constitution generated by `/constitution`
specs/
└── <issue-number>-<slug>/
    ├── spec.md                   # Saved requirements artifact from `/spec-spec`
    ├── plan.md                   # Saved technical plan from `/spec-plan`
    ├── research.md               # Optional technical decision record from `/spec-plan`
    ├── data-model.md             # Optional data design artifact from `/spec-plan`
    ├── quickstart.md             # Optional validation walkthrough from `/spec-plan`
    ├── contracts/                # Optional interface contracts from `/spec-plan`
    └── tasks.md                  # Saved task breakdown from `/spec-tasks`
```

## Reporting Issues

Open an issue if a customization artifact:
- Produces incorrect or inconsistent output
- Is missing a critical step for its use case
- Has unclear descriptions, broken frontmatter, or structural problems that hurt discovery
- Conflicts with another customization artifact's guidance
- Encourages unsafe GitHub-side-effect behavior without explicit intent, repository scoping, or preview-safe guidance

Use the GitHub issue chooser's manual forms when they fit the work:

- [`.github/ISSUE_TEMPLATE/01-report.yml`](.github/ISSUE_TEMPLATE/01-report.yml) for broken, missing, unclear, conflicting, or unsafe customization reports
- [`.github/ISSUE_TEMPLATE/02-change-request.yml`](.github/ISSUE_TEMPLATE/02-change-request.yml) for a bounded change request with clear acceptance criteria and related work

When the work is broader planning, design, decomposition, or issue conversion,
use the chooser links or the prompt-driven paths instead of stretching the
manual forms:

- `/issue` when the right issue shape is still unclear
- `/issue-epic` for umbrella planning that will decompose into multiple issues
- `/issue-spec` for shared design, invariants, or subsystem guidance
- `/issue-slice` for one bounded implementation follow-up
- `/spec-taskstoissues` when an approved `tasks.md` should become tracked GitHub issues

Blank issues stay enabled as an escape hatch when neither manual form fits the
work cleanly.

## Preparing Pull Requests

This repository keeps two GitHub pull request templates:

- [`.github/PULL_REQUEST_TEMPLATE/01-documentation-planning.md`](.github/PULL_REQUEST_TEMPLATE/01-documentation-planning.md) for documentation-only or planning-only changes
- [`.github/PULL_REQUEST_TEMPLATE/02-implementation.md`](.github/PULL_REQUEST_TEMPLATE/02-implementation.md) for implementation changes that should call out focused validation and changed surfaces

GitHub does not show a pull request template chooser automatically. Start from
the [repository compare page](https://github.com/C3Idea/copilot-agents/compare),
choose the correct branches, then append one of these query parameters to the
URL before submitting the PR:

- `?expand=1&template=01-documentation-planning.md`
- `?expand=1&template=02-implementation.md`
