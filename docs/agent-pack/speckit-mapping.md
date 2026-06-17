# Speckit Mapping For hub-v2

## Common Flows

### New frontend-v2 feature

`/speckit-specify` -> optional `/speckit-clarify` -> `/speckit-plan` -> `/speckit-tasks` -> optional `/speckit-analyze` -> `/speckit-implement`

Use after planning:

- `hub-v2-feature-workflow`
- GitNexus `query` or `context` when the feature touches unfamiliar modules
- GitNexus `impact` before changing shared UI or auth symbols

### Backend/API change

`/speckit-specify` -> optional `/speckit-clarify` -> `/speckit-plan` -> `/speckit-tasks` -> `/speckit-implement`

Use after planning:

- `hub-v2-backend-api-change`
- GitNexus `context` for controllers, services, and route relationships
- GitNexus `impact` before editing shared services or auth paths

### Legacy migration

`/speckit-specify` -> `/speckit-clarify` -> `/speckit-plan` -> `/speckit-tasks` -> optional `/speckit-analyze` -> `/speckit-implement`

Use after planning:

- `hub-v2-legacy-migration`
- GitNexus `query` to trace current behavior through legacy modules
- GitNexus `detect_changes` before higher-risk migration commits
