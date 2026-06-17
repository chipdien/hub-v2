<!-- gitnexus:start -->
# hub-v2 AGENTS Overview

This repository uses a controlled hybrid model:

- Speckit is the canonical scoped-work lifecycle.
- GitNexus is the graph-backed analysis layer.
- `CLAUDE.md` remains the primary repo guidance for detailed rules.

## GitNexus Usage

- Use `query` and `context` to explore unfamiliar code.
- Use `impact` before editing shared or high-risk symbols.
- Use `detect_changes` before larger or riskier commits when the graph is current.
- Re-run `npx -y gitnexus@latest analyze --skip-agents-md` when the graph is stale and you want to preserve custom context files.

## Priority

If `AGENTS.md` and `CLAUDE.md` differ, follow `CLAUDE.md` because it contains the repo-specific hybrid rules.

<!-- gitnexus:end -->
