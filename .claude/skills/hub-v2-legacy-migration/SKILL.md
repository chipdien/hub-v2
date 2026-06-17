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
