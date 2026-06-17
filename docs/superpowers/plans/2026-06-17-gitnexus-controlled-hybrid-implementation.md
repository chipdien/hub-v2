# GitNexus Controlled Hybrid Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Install GitNexus for `hub-v2`, configure MCP support where possible, index the repository, and merge GitNexus guidance into the repo without replacing Speckit or local project rules.

**Architecture:** Use GitNexus as a graph-backed analysis layer on top of the existing Speckit workflow. Allow GitNexus to generate its artifacts in a worktree, inspect the resulting diff, then keep only the parts that improve `hub-v2` guidance and align with repo-specific constraints.

**Tech Stack:** GitNexus CLI via `npx`, Git worktrees, MCP editor configuration, Markdown guidance files, Speckit artifacts, Claude local skills.

---

## File Structure

### Files To Modify

- `CLAUDE.md`
- `.specify/memory/constitution.md`
- `docs/agent-pack/README.md`
- `docs/agent-pack/speckit-mapping.md`

### Files To Create

- `AGENTS.md` if GitNexus generates one and it is useful to retain
- `docs/agent-pack/gitnexus.md`
- `docs/superpowers/specs/2026-06-17-gitnexus-controlled-hybrid-design.md`

### Files Expected From GitNexus

- `.gitnexus/`
- GitNexus-generated `.claude/skills/` entries
- possible hook or config artifacts

### Verification Commands

- `npx gitnexus status`
- `npx gitnexus list`
- `git status --short --branch`
- `grep -n "GitNexus\\|impact\\|detect_changes\\|query\\|context" CLAUDE.md .specify/memory/constitution.md docs/agent-pack/README.md docs/agent-pack/speckit-mapping.md docs/agent-pack/gitnexus.md`

### Task 1: Install And Inspect GitNexus

**Files:**

- Modify: none
- Test: GitNexus CLI is runnable and version/help output is available

- [ ] **Step 1: Check GitNexus CLI availability**

Run:

```bash
npx -y gitnexus@latest --help
```

Expected: help output shows GitNexus commands such as `setup`, `analyze`, `list`, and `status`.

- [ ] **Step 2: Record the current repo status before GitNexus changes**

Run:

```bash
git status --short --branch
```

Expected: only the feature branch header is shown before GitNexus-generated artifacts appear.

### Task 2: Configure Global MCP Integration

**Files:**

- Modify: editor config outside the repo if auto-setup succeeds
- Test: `gitnexus setup` finishes or provides actionable fallback output

- [ ] **Step 1: Run GitNexus setup**

Run:

```bash
npx -y gitnexus@latest setup
```

Expected: GitNexus auto-detects supported editors and either configures them or reports what needs manual setup.

- [ ] **Step 2: Capture the result**

Run:

```bash
npx -y gitnexus@latest setup --help
```

Expected: confirms the setup command is available and documents the intended global MCP workflow.

### Task 3: Analyze The Repository With GitNexus

**Files:**

- Create: `.gitnexus/`
- Create or Modify: `AGENTS.md`, `CLAUDE.md`, `.claude/skills/`, hooks, or other GitNexus artifacts
- Test: repo becomes indexed and appears in `gitnexus list`

- [ ] **Step 1: Run GitNexus analyze at repo root**

Run:

```bash
npx -y gitnexus@latest analyze
```

Expected: GitNexus indexes `hub-v2`, creates `.gitnexus/`, and may generate context files or skills.

- [ ] **Step 2: Check index status**

Run:

```bash
npx -y gitnexus@latest status
```

Expected: current repository shows an indexed state rather than “not analyzed”.

- [ ] **Step 3: Check registry visibility**

Run:

```bash
npx -y gitnexus@latest list
```

Expected: the current repo appears in the indexed-repo list.

- [ ] **Step 4: Inspect GitNexus-generated diff**

Run:

```bash
git status --short
```

Expected: generated artifacts are visible and can be reviewed before being kept.

### Task 4: Merge Guidance In Controlled Hybrid Form

**Files:**

- Modify: `CLAUDE.md`
- Modify: `.specify/memory/constitution.md`
- Modify: `docs/agent-pack/README.md`
- Modify: `docs/agent-pack/speckit-mapping.md`
- Create: `docs/agent-pack/gitnexus.md`
- Test: repo guidance clearly assigns Speckit and GitNexus different roles

- [ ] **Step 1: Update `CLAUDE.md`**

Add guidance that:

- keeps Speckit as the canonical lifecycle
- describes GitNexus as the graph-backed analysis layer
- tells agents when to use `query`, `context`, `impact`, and `detect_changes`
- tells agents to re-run `npx gitnexus analyze` when the graph is stale

- [ ] **Step 2: Update the constitution**

Add workflow rules that:

- preserve project-specific constraints over generated tool guidance
- encourage GitNexus for blast radius and context on shared symbols
- require caution around stale graph data

- [ ] **Step 3: Update the docs**

Document:

- what Speckit owns
- what GitNexus owns
- how to use GitNexus safely in `hub-v2`
- what to do after large changes or before high-risk commits

- [ ] **Step 4: Keep or trim generated artifacts intentionally**

Retain only the GitNexus-generated files that help the repo. Remove or rewrite any generated text that conflicts with `hub-v2` conventions.

### Task 5: Verify And Commit The Result

**Files:**

- Modify: none beyond Task 4 outputs
- Test: GitNexus works and repo guidance reflects the controlled hybrid model

- [ ] **Step 1: Verify GitNexus is active**

Run:

```bash
npx -y gitnexus@latest status
npx -y gitnexus@latest list
```

Expected: both commands succeed and the repo remains registered.

- [ ] **Step 2: Verify repo guidance mentions GitNexus intentionally**

Run:

```bash
grep -n "GitNexus\\|impact\\|detect_changes\\|query\\|context" CLAUDE.md .specify/memory/constitution.md docs/agent-pack/README.md docs/agent-pack/speckit-mapping.md docs/agent-pack/gitnexus.md
```

Expected: all major guidance files mention GitNexus in the right role.

- [ ] **Step 3: Check final git status**

Run:

```bash
git status --short --branch
```

Expected: the diff is limited to intended GitNexus artifacts and controlled repo guidance updates.

## Self-Review

### Spec Coverage

- GitNexus installation is handled by Tasks 1 through 3.
- controlled hybrid guidance merge is handled by Task 4.
- verification and handoff are handled by Task 5.

### Placeholder Scan

- No `TODO`, `TBD`, or deferred implementation markers remain.
- Every task names exact files and commands.

### Path Consistency

- All repo-local guidance updates target existing files in this repository.
- GitNexus-generated files are treated as reviewable outputs, not unconditional final artifacts.
