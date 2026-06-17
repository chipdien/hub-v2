<!-- markdownlint-disable MD041 MD060 -->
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

## GitNexus Role

GitNexus complements Speckit in this repo. Use Speckit for scoped work lifecycle and use GitNexus for graph-backed code understanding when the task needs dependency, call-chain, or blast-radius visibility.

## hub-v2 Rules

- Prefer `frontend-v2` over legacy `frontend`.
- Keep v2 auth isolated from legacy auth.
- Use `v2.token` and `v2.user` for storage keys.
- Put server state in TanStack Query, not Zustand.
- Use Zustand only for UI or client-only state.
- Keep the UI in a light ERP dashboard style with restrained green accents.
- Treat `.claude/skills/dashboard/` as the visual-direction source for dashboard pages, layout shells, cards, tables, filters, and analytics-heavy UI.
- Preserve role-aware navigation behavior.
- Assume the backend API base is `http://localhost:5001/api` unless the task says otherwise.
- Keep repo-local guidance authoritative even if generated GitNexus text suggests a more generic workflow.

## Local Skills

When work is domain-specific, use the local repo skills in `.claude/skills/` after entering the relevant Speckit phase:

- `hub-v2-feature-workflow`
- `hub-v2-backend-api-change`
- `hub-v2-legacy-migration`
- `dashboard` for visual direction and dashboard UI design rules

<!-- gitnexus:start -->
# GitNexus — Code Intelligence

This project is indexed by GitNexus as **hub-v2**. Use GitNexus when normal file search is not enough and you need graph-backed context about symbols, dependencies, or change impact.

> To refresh the graph, prefer `npx -y gitnexus@latest analyze`. Once this repo's custom context files are settled, use `npx -y gitnexus@latest analyze --skip-agents-md` to avoid overwriting local `AGENTS.md` and `CLAUDE.md` edits.

## Use GitNexus For

- exploring unfamiliar code paths where grep results are too shallow
- checking callers and downstream impact before changing shared symbols
- understanding controllers, services, route entrypoints, auth flows, and cross-module execution paths
- confirming that a larger diff affects the intended symbols and processes only
- performing coordinated rename work more safely than plain text replacement

## Preferred Tool Choice

- Use `query({ query: "concept" })` when you need process-aware search.
- Use `context({ name: "symbolName" })` when you need callers, callees, and surrounding symbol context.
- Use `impact({ target: "symbolName", direction: "upstream" })` before editing shared or high-risk symbols.
- Use `detect_changes()` before larger or riskier commits when GitNexus is available and up to date.
- Use `rename` for coordinated multi-file rename work instead of blind find-and-replace.

## Guardrails

- Do not let GitNexus replace the Speckit lifecycle.
- Do not trust GitNexus results if the index is stale; re-run `analyze` first.
- Do not require `impact` for every trivial local edit; reserve it for shared or high-risk changes.
- Do not ignore HIGH or CRITICAL impact output without surfacing that risk.

## Resources

| Resource | Use for |
|----------|---------|
| `gitnexus://repo/hub-v2/context` | Codebase overview, check index freshness |
| `gitnexus://repo/hub-v2/clusters` | All functional areas |
| `gitnexus://repo/hub-v2/processes` | All execution flows |
| `gitnexus://repo/hub-v2/process/{name}` | Step-by-step execution trace |

## Local GitNexus Skills

| Task | Read this skill file |
|------|---------------------|
| Understand architecture / "How does X work?" | `.claude/skills/gitnexus/gitnexus-exploring/SKILL.md` |
| Blast radius / "What breaks if I change X?" | `.claude/skills/gitnexus/gitnexus-impact-analysis/SKILL.md` |
| Trace bugs / "Why is X failing?" | `.claude/skills/gitnexus/gitnexus-debugging/SKILL.md` |
| Rename / extract / split / refactor | `.claude/skills/gitnexus/gitnexus-refactoring/SKILL.md` |
| Tools, resources, schema reference | `.claude/skills/gitnexus/gitnexus-guide/SKILL.md` |
| Index, status, clean, wiki CLI commands | `.claude/skills/gitnexus/gitnexus-cli/SKILL.md` |

<!-- gitnexus:end -->
