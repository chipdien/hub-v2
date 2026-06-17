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
