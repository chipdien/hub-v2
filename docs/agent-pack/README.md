# hub-v2 Agent Pack

This folder documents the repo-local guidance that complements Spec Kit in `hub-v2`.

## What Speckit Owns

- specification flow
- clarification
- planning
- task generation
- analysis
- implementation

## What GitNexus Owns

- graph-backed repository search
- symbol context across callers and callees
- blast radius analysis for shared code
- diff-to-symbol or diff-to-process inspection
- safer coordinated rename workflow

## What hub-v2 Local Guidance Owns

- architectural boundaries between legacy and v2
- role-aware ERP UI conventions
- auth isolation rules
- backend integration reminders
- migration checklists

## Controlled Hybrid

- Start with Speckit for scoped work.
- Bring in GitNexus when the task needs more than plain file search.
- Keep local repo guidance authoritative when generated tool guidance is too generic.
- Re-run `npx -y gitnexus@latest analyze` when the graph is stale.
