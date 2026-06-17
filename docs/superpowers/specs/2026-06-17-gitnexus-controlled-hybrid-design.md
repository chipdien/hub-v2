# GitNexus Controlled Hybrid Design For hub-v2

## Summary

This document defines how `hub-v2` should adopt GitNexus without letting GitNexus-generated guidance replace the repo's existing Speckit workflow or local project rules.

The chosen model is **controlled hybrid**:

- Speckit remains the canonical workflow lifecycle
- GitNexus becomes the code-intelligence and graph-awareness layer
- repo-local rules in `CLAUDE.md` and `.specify/memory/constitution.md` are updated to tell agents when and how to use GitNexus

## Goals

- Install GitNexus for this repository.
- Configure global MCP for compatible editors if the environment supports it.
- Index `hub-v2` with GitNexus.
- Keep Speckit as the default lifecycle for scoped work.
- Merge only the useful GitNexus guidance into the repo instead of accepting all generated text blindly.
- Update repo rules so agents use GitNexus tools intentionally and safely.

## Non-Goals

- Replacing Speckit with GitNexus.
- Letting GitNexus overwrite repo-specific architectural decisions.
- Turning every task into a GitNexus-first workflow.
- Rewriting all local skills around GitNexus.

## Current State

The repository already has:

- Speckit installed with Claude integration
- `CLAUDE.md` as the main agent entrypoint
- `.specify/memory/constitution.md` for project rules
- local `.claude/skills/` for repo-specific workflows

The repository does not yet have:

- GitNexus index data
- GitNexus MCP setup
- GitNexus-generated skills or hooks
- GitNexus-specific rules in repo guidance

## GitNexus Facts That Matter

Based on the upstream documentation:

- `npx gitnexus analyze` indexes the repository and can install skills, hooks, and agent context files
- `npx gitnexus setup` configures global MCP integration for supported editors
- GitNexus provides MCP tools such as `query`, `context`, `impact`, `detect_changes`, `rename`, and `cypher`
- GitNexus can detect stale indexes and expects re-analysis after meaningful code changes
- GitNexus guardrails strongly recommend `impact` before editing shared symbols and `detect_changes` before commit

## Chosen Integration Model

### Layer 1: Speckit Owns Lifecycle

Speckit remains responsible for:

- `constitution`
- `specify`
- `clarify`
- `plan`
- `tasks`
- `analyze`
- `implement`

This remains the default workflow for new scoped work in `hub-v2`.

### Layer 2: GitNexus Owns Deep Code Understanding

GitNexus is used when agents need:

- dependency and call-chain visibility
- blast radius analysis
- symbol context
- graph-backed repository search
- diff-to-process mapping
- coordinated rename support

GitNexus should support planning and implementation, not replace them.

### Layer 3: hub-v2 Rules Still Own Domain Constraints

The repo keeps control over:

- architectural boundaries between legacy and v2
- auth isolation with `v2.token` and `v2.user`
- role-aware ERP UX
- backend API assumptions
- local workflow priorities

## Controlled Hybrid Rules

### Rule 1: Speckit First, GitNexus Next

For non-trivial work, agents still enter through Speckit first. GitNexus is brought in after scope is clear and the task needs graph-backed context.

### Rule 2: Use GitNexus For Shared-Symbol Risk

If a change touches shared functions, classes, controllers, services, or routing entrypoints, agents should prefer GitNexus `impact` or `context` before editing.

### Rule 3: Reindex When The Graph Is Stale

If GitNexus reports stale data or repository changes are large enough to invalidate graph expectations, agents should run `npx gitnexus analyze` again before trusting tool output.

### Rule 4: Detect Changes Before High-Risk Completion

Before large commits or handoff on high-risk code changes, agents should use GitNexus `detect_changes` when available to confirm the affected symbols and processes are expected.

### Rule 5: Preserve Local Guidance

If GitNexus generates `CLAUDE.md`, `AGENTS.md`, hooks, or skills, those outputs are inputs for review. They are not accepted blindly if they conflict with local repo guidance.

## Files And Artifacts To Expect

The implementation may create or modify:

- `.gitnexus/` in the repo
- `AGENTS.md`
- `CLAUDE.md`
- `.claude/skills/` from GitNexus
- editor MCP config outside the repo

The implementation should also update:

- `.specify/memory/constitution.md`
- `docs/agent-pack/README.md`
- `docs/agent-pack/speckit-mapping.md`
- a new GitNexus usage note in `docs/agent-pack/`

## CLAUDE.md Changes

`CLAUDE.md` should be updated to:

- keep Speckit as the canonical lifecycle
- mention GitNexus as the graph-backed code intelligence layer
- describe when to use `query`, `context`, `impact`, and `detect_changes`
- explain when to re-run `npx gitnexus analyze`
- warn against accepting GitNexus-generated context files blindly

## Constitution Changes

The constitution should be updated to add workflow rules such as:

- use Speckit first for scoped work
- use GitNexus for blast radius and symbol context when the graph is available
- reindex before trusting stale graph data
- preserve project-specific constraints over generated tool guidance

## Documentation Changes

The repo-local docs should explain:

- what Speckit owns
- what GitNexus owns
- when to use GitNexus tools
- how to recover from stale graph issues
- how GitNexus fits into repo conventions

## Installation Plan

The installation should happen in this order:

1. configure an isolated worktree
2. install or invoke GitNexus CLI
3. run `gitnexus setup`
4. run `gitnexus analyze` in `hub-v2`
5. inspect generated files and diff
6. merge useful guidance into repo-local files
7. verify repo state and GitNexus status

## Risks

### Risk 1: GitNexus Overwrites `CLAUDE.md`

Mitigation:

- run installation in a worktree
- inspect the diff before keeping changes
- merge useful content into the repo's preferred structure

### Risk 2: MCP Setup Fails Or Is Partial

Mitigation:

- inspect command output
- fall back to manual configuration if auto-setup cannot complete cleanly
- record exactly what was configured

### Risk 3: Hook Or Skill Conflict

Mitigation:

- keep Speckit and local skills as the first-class repo workflow
- let GitNexus skills exist as supporting skills only
- document the priority order in `CLAUDE.md`

### Risk 4: Stale Graph Trust

Mitigation:

- add explicit reindex rules
- mention stale index recovery in docs and guidance

## Acceptance Criteria

This integration is complete when:

- GitNexus is installed and can analyze the repo
- global MCP setup has been attempted and its result is recorded
- the repo has a `.gitnexus/` index
- `CLAUDE.md` and constitution mention GitNexus in a controlled hybrid model
- repo docs explain how GitNexus should be used alongside Speckit
- no local repo rule has been unintentionally replaced by GitNexus-generated defaults
