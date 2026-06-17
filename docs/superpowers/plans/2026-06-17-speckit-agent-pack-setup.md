# Speckit And hub-v2 Agent Pack Setup Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Install Spec Kit in `hub-v2`, make it the default spec workflow, and add repo-local guidance for the `hub-v2` architecture and delivery rules.

**Architecture:** Speckit provides the core lifecycle and agent integration files. Project-specific guidance is layered on top by updating the generated `CLAUDE.md`, replacing the constitution template with `hub-v2` principles, and adding a small set of local Claude skills plus human-readable docs under `docs/agent-pack/`.

**Tech Stack:** `uv`, `specify-cli`, Spec Kit Claude integration, Markdown documentation, repo-local Claude skills.

---

## File Structure

### Speckit-generated files to create or verify

- `.specify/init-options.json`
- `.specify/integration.json`
- `.specify/memory/constitution.md`
- `.specify/scripts/bash/check-prerequisites.sh`
- `.specify/scripts/bash/common.sh`
- `.specify/scripts/bash/create-new-feature.sh`
- `.specify/scripts/bash/setup-plan.sh`
- `.specify/scripts/bash/setup-tasks.sh`
- `.specify/templates/checklist-template.md`
- `.specify/templates/constitution-template.md`
- `.specify/templates/plan-template.md`
- `.specify/templates/spec-template.md`
- `.specify/templates/tasks-template.md`
- `.specify/workflows/workflow-registry.json`
- `.claude/skills/speckit-constitution/SKILL.md`
- `.claude/skills/speckit-specify/SKILL.md`
- `.claude/skills/speckit-plan/SKILL.md`
- `.claude/skills/speckit-tasks/SKILL.md`
- `.claude/skills/speckit-implement/SKILL.md`
- `CLAUDE.md`

### Repo-local files to create or modify

- Modify: `CLAUDE.md`
- Modify: `.specify/memory/constitution.md`
- Create: `.gitignore`
- Create: `.claude/skills/hub-v2-feature-workflow/SKILL.md`
- Create: `.claude/skills/hub-v2-backend-api-change/SKILL.md`
- Create: `.claude/skills/hub-v2-legacy-migration/SKILL.md`
- Create: `docs/agent-pack/README.md`
- Create: `docs/agent-pack/speckit-mapping.md`
- Create: `docs/agent-pack/checklists/migration.md`
- Create: `docs/agent-pack/checklists/api.md`
- Create: `docs/agent-pack/checklists/ui.md`
- Create: `docs/agent-pack/checklists/verification.md`

### Verification commands to use during execution

- `uv --version`
- `specify init --help`
- `specify check`
- `find .specify .claude -maxdepth 3 | sort`
- `find docs/agent-pack .claude/skills -maxdepth 3 -type f | sort`
- `git status --short`

### Task 1: Install And Verify Speckit CLI

**Files:**

- Create: none
- Modify: none
- Test: repository state remains unchanged after tool installation

- [ ] **Step 1: Verify `uv` is available**

Run:

```bash
uv --version
```

Expected: prints a valid `uv` version such as `uv 0.x.y`.

- [ ] **Step 2: Install or refresh `specify-cli` from the official repository**

Run:

```bash
uv tool install specify-cli --force --from git+https://github.com/github/spec-kit.git
```

Expected: finishes without error and reports the tool install or refresh.

- [ ] **Step 3: Confirm the live CLI syntax before using it in the repo**

Run:

```bash
specify init --help
```

Expected: usage text includes `--integration` and `--here`.

- [ ] **Step 4: Check integration prerequisites**

Run:

```bash
specify check
```

Expected: prints tool checks for Git and supported coding agents. Missing Claude tooling is acceptable because repository scaffolding will use `--ignore-agent-tools`.

### Task 2: Initialize Speckit In The Current Repository

**Files:**

- Create: `.specify/init-options.json`
- Create: `.specify/integration.json`
- Create: `.specify/memory/constitution.md`
- Create: `.specify/scripts/bash/check-prerequisites.sh`
- Create: `.specify/scripts/bash/common.sh`
- Create: `.specify/scripts/bash/create-new-feature.sh`
- Create: `.specify/scripts/bash/setup-plan.sh`
- Create: `.specify/scripts/bash/setup-tasks.sh`
- Create: `.specify/templates/checklist-template.md`
- Create: `.specify/templates/constitution-template.md`
- Create: `.specify/templates/plan-template.md`
- Create: `.specify/templates/spec-template.md`
- Create: `.specify/templates/tasks-template.md`
- Create: `.specify/workflows/workflow-registry.json`
- Create: `.claude/skills/speckit-constitution/SKILL.md`
- Create: `.claude/skills/speckit-specify/SKILL.md`
- Create: `.claude/skills/speckit-plan/SKILL.md`
- Create: `.claude/skills/speckit-tasks/SKILL.md`
- Create: `.claude/skills/speckit-implement/SKILL.md`
- Create: `CLAUDE.md`
- Test: generated tree exists and is readable

- [ ] **Step 1: Initialize Speckit with Claude integration**

Run:

```bash
specify init --here --integration claude --ignore-agent-tools --force
```

Expected: output ends with `Project ready.` and mentions skills installed to `.claude/skills`.

- [ ] **Step 2: Inspect generated directories**

Run:

```bash
find .specify .claude -maxdepth 3 | sort
```

Expected: includes `.specify/memory/constitution.md`, `.specify/templates`, and `.claude/skills/speckit-*`.

- [ ] **Step 3: Inspect the generated entrypoint file**

Run:

```bash
sed -n '1,80p' CLAUDE.md
```

Expected: file contains a Speckit-managed block wrapped by `<!-- SPECKIT START -->` and `<!-- SPECKIT END -->`.

- [ ] **Step 4: Commit the clean Speckit bootstrap before local customization**

Run:

```bash
git add .specify .claude CLAUDE.md
git commit -m "chore: initialize spec kit"
```

Expected: commit succeeds and the repository now has a clean baseline for later diffs.

### Task 3: Harden Repo Entry Points And Ignore Local Claude Secrets

**Files:**

- Create: `.gitignore`
- Modify: `CLAUDE.md`
- Test: `CLAUDE.md` keeps the Speckit block and adds local guidance below it

- [ ] **Step 1: Create `.gitignore` entries for local Claude artifacts that should not be committed**

Write this file content:

```gitignore
.claude/settings.local.json
.claude/projects/
```

- [ ] **Step 2: Replace `CLAUDE.md` with a Speckit-managed header plus `hub-v2` guidance**

Write this file content:

```md
<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->

# hub-v2 Agent Guidance

This repository uses Spec Kit as the default workflow for new work.

## Default Flow

Use the Speckit skill chain for scoped work:

1. `/speckit-constitution` for project principles when missing or outdated
2. `/speckit-specify` for the product-facing requirement
3. `/speckit-clarify` when ambiguity remains before planning
4. `/speckit-plan` for technical design
5. `/speckit-tasks` for executable breakdown
6. `/speckit-analyze` before implementation when cross-artifact checks matter
7. `/speckit-implement` to execute the approved task list

## hub-v2 Rules

- Prefer `frontend-v2` over legacy `frontend`.
- Keep v2 auth isolated from legacy auth.
- Use `v2.token` and `v2.user` for storage keys.
- Put server state in TanStack Query, not Zustand.
- Use Zustand only for UI or client-only state.
- Keep the UI in a light ERP dashboard style with restrained green accents.
- Preserve role-aware navigation behavior.
- Assume the backend API base is `http://localhost:5001/api` unless the task says otherwise.

## Local Skills

When work is domain-specific, use the local repo skills in `.claude/skills/` after entering the relevant Speckit phase:

- `hub-v2-feature-workflow`
- `hub-v2-backend-api-change`
- `hub-v2-legacy-migration`
```

- [ ] **Step 3: Verify the entrypoint file structure**

Run:

```bash
sed -n '1,220p' CLAUDE.md
```

Expected: the file starts with the untouched Speckit block and then the new `hub-v2` guidance.

- [ ] **Step 4: Commit the repo entrypoint adjustments**

Run:

```bash
git add .gitignore CLAUDE.md
git commit -m "docs: add hub-v2 speckit guidance"
```

Expected: commit succeeds with only `.gitignore` and `CLAUDE.md` changes staged.

### Task 4: Replace The Constitution Template With hub-v2 Principles

**Files:**

- Modify: `.specify/memory/constitution.md`
- Test: constitution contains concrete principles instead of placeholders

- [ ] **Step 1: Replace the template with the approved project constitution**

Write this file content:

```md
# hub-v2 Constitution

## Core Principles

### I. V2 Boundary First

`frontend-v2` is the default target for new work. Legacy `frontend` remains separate unless a task explicitly covers migration or compatibility work. Changes must preserve the isolation between old and new application boundaries.

### II. Query-First Server State

All server state belongs in TanStack Query. Zustand is reserved for UI-only or client-only state. Plans and implementations must not move backend payload ownership into Zustand as a convenience shortcut.

### III. Auth Separation Is Non-Negotiable

v2 authentication stays isolated from legacy authentication. Local storage keys remain `v2.token` and `v2.user`. Any change touching login, session restoration, logout, or role resolution must explicitly consider legacy collision risks.

### IV. Role-Aware ERP UX

The UI follows a light ERP dashboard style with white cards, thin borders, soft shadows, and restrained green accents. Navigation must preserve role-based visibility and the default shell remains `Sider + Topbar` unless a feature spec approves a deviation.

### V. Verification Before Completion

No change is complete until it has been verified. Every plan and implementation must include a validation path appropriate to risk, including command output, focused tests, or targeted manual checks when automated tests are not the right tool.

## Technical Constraints

- Default frontend stack: React, Vite, Ant Design, Zustand, TanStack Query.
- Default backend API base: `http://localhost:5001/api`.
- Prefer feature-based structure in `frontend-v2/src/features/`.
- Migrate legacy behavior module by module instead of broad rewrite passes.
- External integrations such as Nocobase must be called out explicitly in plans when affected.

## Workflow Rules

- Speckit is the canonical workflow for new scoped work in this repo.
- Use `/speckit-specify` for the what and why.
- Use `/speckit-clarify` before planning if ambiguity remains.
- Use `/speckit-plan` and `/speckit-tasks` before implementation for non-trivial work.
- Use local `hub-v2` Claude skills only as domain adapters, not as replacements for Speckit.

## Governance

This constitution overrides ad hoc preferences during planning and implementation. Amendments require updating this file and related repo guidance in `CLAUDE.md` when the project rules change.

**Version**: 1.0.0 | **Ratified**: 2026-06-17 | **Last Amended**: 2026-06-17
```

- [ ] **Step 2: Verify all placeholders are gone**

Run:

```bash
grep -n "\\[PROJECT_NAME\\]\\|\\[PRINCIPLE_\\|\\[SECTION_" .specify/memory/constitution.md
```

Expected: no matches.

- [ ] **Step 3: Commit the constitution**

Run:

```bash
git add .specify/memory/constitution.md
git commit -m "docs: define hub-v2 constitution"
```

Expected: commit succeeds with the constitution file only.

### Task 5: Add Local Claude Skills For hub-v2 Workflows

**Files:**

- Create: `.claude/skills/hub-v2-feature-workflow/SKILL.md`
- Create: `.claude/skills/hub-v2-backend-api-change/SKILL.md`
- Create: `.claude/skills/hub-v2-legacy-migration/SKILL.md`
- Test: the new skills are discoverable under `.claude/skills`

- [ ] **Step 1: Create the frontend workflow skill**

Write `.claude/skills/hub-v2-feature-workflow/SKILL.md`:

```md
# hub-v2 Feature Workflow

Use this skill when implementing a new or expanded `frontend-v2` feature.

## Rules

- Follow Speckit phases first: specify, clarify if needed, plan, tasks, analyze if needed, implement.
- Keep server state in TanStack Query.
- Keep UI-only state in Zustand.
- Follow feature-based structure under `frontend-v2/src/features/`.
- Preserve the light ERP dashboard visual style.
- Do not pull legacy auth behavior into v2.

## Checklist

1. Confirm the feature belongs in `frontend-v2`.
2. Identify the feature folder and route entrypoint.
3. Separate server state from UI state.
4. Check role-aware menu or page visibility impacts.
5. Verify the change against the intended backend endpoint.
```

- [ ] **Step 2: Create the backend change skill**

Write `.claude/skills/hub-v2-backend-api-change/SKILL.md`:

```md
# hub-v2 Backend API Change

Use this skill when a task changes backend controllers, services, auth logic, or external integrations tied to `hub-v2`.

## Rules

- Follow Speckit phases before coding.
- State the affected controller and service boundaries explicitly.
- Call out Nocobase or external integration risks when present.
- Preserve compatibility with the current API base at `http://localhost:5001/api`.
- Prefer focused fixes over broad refactors.

## Checklist

1. List the inbound route or controller entrypoint.
2. List the service or integration layer affected.
3. State whether auth or role behavior changes.
4. Note external API or Nocobase sensitivity.
5. Define verification commands before implementation closes.
```

- [ ] **Step 3: Create the migration skill**

Write `.claude/skills/hub-v2-legacy-migration/SKILL.md`:

```md
# hub-v2 Legacy Migration

Use this skill when moving behavior from legacy `frontend` to `frontend-v2`.

## Rules

- Migrate one module at a time.
- Keep v2 auth and storage isolated from legacy.
- Match existing business behavior before polishing structure.
- Do not refactor unrelated legacy areas during a migration step.

## Checklist

1. Name the legacy module being migrated.
2. Define the target location in `frontend-v2`.
3. List shared business rules that must remain consistent.
4. Check role-based navigation or visibility differences.
5. Verify no legacy storage keys leaked into v2 behavior.
```

- [ ] **Step 4: Verify the skills are present**

Run:

```bash
find .claude/skills -maxdepth 2 -type f | sort
```

Expected: includes the three new `hub-v2-*` skills alongside the generated `speckit-*` skills.

- [ ] **Step 5: Commit the local skills**

Run:

```bash
git add .claude/skills/hub-v2-feature-workflow/SKILL.md .claude/skills/hub-v2-backend-api-change/SKILL.md .claude/skills/hub-v2-legacy-migration/SKILL.md
git commit -m "docs: add hub-v2 claude skills"
```

Expected: commit succeeds with only the three local skill files.

### Task 6: Add Human-Readable Agent Pack Docs And Checklists

**Files:**

- Create: `docs/agent-pack/README.md`
- Create: `docs/agent-pack/speckit-mapping.md`
- Create: `docs/agent-pack/checklists/migration.md`
- Create: `docs/agent-pack/checklists/api.md`
- Create: `docs/agent-pack/checklists/ui.md`
- Create: `docs/agent-pack/checklists/verification.md`
- Test: docs explain the Speckit flow and local conventions clearly

- [ ] **Step 1: Create the agent-pack overview**

Write `docs/agent-pack/README.md`:

```md
# hub-v2 Agent Pack

This folder documents the repo-local guidance that complements Spec Kit in `hub-v2`.

## What Speckit Owns

- specification flow
- clarification
- planning
- task generation
- analysis
- implementation

## What hub-v2 Local Guidance Owns

- architectural boundaries between legacy and v2
- role-aware ERP UI conventions
- auth isolation rules
- backend integration reminders
- migration checklists
```

- [ ] **Step 2: Create the Speckit phase mapping**

Write `docs/agent-pack/speckit-mapping.md`:

```md
# Speckit Mapping For hub-v2

## Common Flows

### New frontend-v2 feature

`/speckit-specify` -> optional `/speckit-clarify` -> `/speckit-plan` -> `/speckit-tasks` -> optional `/speckit-analyze` -> `/speckit-implement`

Use after planning: `hub-v2-feature-workflow`

### Backend/API change

`/speckit-specify` -> optional `/speckit-clarify` -> `/speckit-plan` -> `/speckit-tasks` -> `/speckit-implement`

Use after planning: `hub-v2-backend-api-change`

### Legacy migration

`/speckit-specify` -> `/speckit-clarify` -> `/speckit-plan` -> `/speckit-tasks` -> optional `/speckit-analyze` -> `/speckit-implement`

Use after planning: `hub-v2-legacy-migration`
```

- [ ] **Step 3: Create the migration checklist**

Write `docs/agent-pack/checklists/migration.md`:

```md
# Migration Checklist

- Confirm the legacy module name and target `frontend-v2` feature folder.
- Preserve business behavior before visual cleanup.
- Keep auth keys in the `v2.*` namespace only.
- Recheck role-based menu or page visibility.
- Verify no unrelated legacy refactor slipped into the migration.
```

- [ ] **Step 4: Create the API checklist**

Write `docs/agent-pack/checklists/api.md`:

```md
# API Checklist

- Name the controller entrypoint.
- Name the service or integration layer.
- Confirm the expected base URL or proxy target.
- Call out external API or Nocobase sensitivity.
- Define verification steps before implementation closes.
```

- [ ] **Step 5: Create the UI checklist**

Write `docs/agent-pack/checklists/ui.md`:

```md
# UI Checklist

- Keep the light ERP dashboard style.
- Prefer white cards and thin borders.
- Use restrained green accents instead of saturating the full layout.
- Check responsive layout and role-aware visibility.
- Keep server data logic out of UI-only stores.
```

- [ ] **Step 6: Create the verification checklist**

Write `docs/agent-pack/checklists/verification.md`:

```md
# Verification Checklist

- Run the narrowest useful automated checks first.
- Record command output for high-risk changes.
- Recheck auth, routing, or role-sensitive behavior when touched.
- Do not claim completion without explicit verification evidence.
```

- [ ] **Step 7: Commit the human-readable docs**

Run:

```bash
git add docs/agent-pack
git commit -m "docs: add hub-v2 agent pack docs"
```

Expected: commit succeeds with the six documentation files.

### Task 7: Final Verification And Handoff

**Files:**

- Modify: none
- Test: repository contains expected Speckit and `hub-v2` guidance files

- [ ] **Step 1: Confirm all expected files exist**

Run:

```bash
find .specify .claude docs/agent-pack -maxdepth 3 | sort
```

Expected: output includes Speckit infrastructure, three `hub-v2` skills, and the agent-pack docs.

- [ ] **Step 2: Confirm the constitution and entrypoint files contain the expected `hub-v2` terms**

Run:

```bash
grep -n "hub-v2\\|TanStack Query\\|v2.token\\|frontend-v2" CLAUDE.md .specify/memory/constitution.md
```

Expected: matches appear in both files with no placeholder text.

- [ ] **Step 3: Confirm working tree status**

Run:

```bash
git status --short
```

Expected: clean working tree after the final commit.

- [ ] **Step 4: Create the final setup commit if anything remains**

Run:

```bash
git add .gitignore CLAUDE.md .specify/memory/constitution.md .claude/skills docs/agent-pack
git commit -m "feat: add hub-v2 speckit guidance pack"
```

Expected: skip this step if `git status --short` is already clean; otherwise commit the remaining staged changes.

## Self-Review

### Spec Coverage

- Speckit installation: covered by Tasks 1 and 2.
- Official workflow adoption: covered by Tasks 2, 3, and 4.
- `hub-v2` constitution: covered by Task 4.
- Repo-local agent guidance: covered by Tasks 3, 5, and 6.
- Verification and consistent handoff: covered by Task 7.

### Placeholder Scan

- No `TODO`, `TBD`, or abstract "implement later" steps remain.
- All file creations and replacements include exact paths and concrete content.
- All command steps include expected results.

### Type And Path Consistency

- The plan uses the live Spec Kit CLI syntax: `--integration claude`, not `--ai claude`.
- The plan targets the live generated files: `CLAUDE.md`, `.claude/skills/`, and `.specify/memory/constitution.md`.
- The local adapter layer uses `.claude/skills/` so it aligns with the chosen Claude integration instead of introducing a parallel agent directory.
