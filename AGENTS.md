# Agent Instructions

## Workspace Rules

- Keep all new work inside `docs/` or `tools/` unless a task clearly needs another folder.
- Prefer small, readable changes that preserve the existing layout.
- Use Markdown for notes, decisions, and runbooks.
- Keep code and documentation separated.
- If a change affects both documentation and code, update the docs in the same change.
- Whenever we brainstorm and land on a technical decision, add or update the relevant docs before finishing the task.
- Prefer recording decisions in `docs/decisions/` and supporting details in `docs/architecture/` or `docs/runbooks/`.
- If the user says `approved` or gives the same intent for a finished change, commit the work and push it to `origin/main`.

## Folder Map

- `docs/` is for decisions, architecture, and operating notes.
- `tools/` is for runnable workflow code and supporting assets.
