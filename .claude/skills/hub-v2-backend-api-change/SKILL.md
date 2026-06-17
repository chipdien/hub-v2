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
