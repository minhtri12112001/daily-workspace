# Folder Structures

These structures are designed to stay readable as the workspace grows.

## 1. Workspace Structure

Use this at the repository root:

```text
daily-workspace/
  docs/
    decisions/
    architecture/
    runbooks/
  tools/
    binance-futures/
    shared/
  scripts/
  archives/
```

Why this works:

- `docs/` keeps decisions separate from code
- `tools/` groups runnable automation by workflow
- `shared/` prevents duplication across tools
- `archives/` keeps old notes out of the active path

## 2. Tool Structure

Use this inside each tool folder:

```text
tools/binance-futures/
  src/
  config/
  tests/
  docs/
  scripts/
```

Why this works:

- `src/` contains the actual logic
- `config/` keeps rules and environment-specific settings
- `tests/` protects the workflow as it changes
- `docs/` stores workflow-specific notes close to the tool
- `scripts/` holds helper actions that should stay with the tool

## Docs Structure

Suggested docs layout:

```text
docs/
  decisions/
  architecture/
  runbooks/
```

Use it like this:

- `decisions/` for why we chose something
- `architecture/` for how the workspace is organized
- `runbooks/` for how to operate a tool safely

