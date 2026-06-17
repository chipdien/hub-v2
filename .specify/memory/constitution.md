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
- Use GitNexus as the graph-backed analysis layer when the task needs symbol context, dependency awareness, or blast-radius checks.
- Prefer GitNexus `impact` before editing shared or high-risk symbols such as route entrypoints, auth logic, controllers, and cross-module services.
- Prefer GitNexus `detect_changes` before larger or higher-risk commits when the repo is indexed and the graph is current.
- Re-run `npx -y gitnexus@latest analyze` before trusting stale GitNexus output after significant changes.
- Preserve repo-specific guidance over generic generated tool guidance if they conflict.

## Governance

This constitution overrides ad hoc preferences during planning and implementation. Amendments require updating this file and related repo guidance in `CLAUDE.md` when the project rules change.

**Version**: 1.0.0 | **Ratified**: 2026-06-17 | **Last Amended**: 2026-06-17
