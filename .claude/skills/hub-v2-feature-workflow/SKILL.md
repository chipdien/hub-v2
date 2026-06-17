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
