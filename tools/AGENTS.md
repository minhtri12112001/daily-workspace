# Agent Instructions for `tools/`

- Store runnable workflow code here, with one isolated folder per tool.
- Keep the tool structure predictable: `src/`, `config/`, `tests/`, and `docs/` when needed.
- Favor TypeScript for new workflow code unless a specific task requires something else.
- Keep secrets out of the repository and use `.env` or environment variables.
- Update or add matching documentation in `docs/` when tool behavior changes.

