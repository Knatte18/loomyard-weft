## Goal

```markdown
Imported from [issue #414](https://github.com/Knatte18/loomyard/issues/414).

## What happened

The webster implementer prompt for a `Rename` card says to run the hub's rename tool from `language.rename_tools`:

> For a Python symbol, rename it with rope from the worktree root, one rope rename per symbol pair.

Rope was installed neither in the system Python nor in the project's environment, and there was no `python` on PATH.
The agent found its own way: `uv run --no-project --with rope python <script>`, which left the project unchanged.

## Why it is abnormal

lym prescribes a tool it neither provides nor checks for.
Each agent that gets a Python rename has to work out how to run it, and one could instead add rope to the project's dependencies or rename by hand.

## Operator decision (2026-12-07)

uv is the Python tool: the operator uses neither venv nor poetry.
The rename instruction names a runnable uv invocation, `uv run --no-project --with rope python`, which leaves the project's dependencies unchanged.

## What to do

- Have the Python rename instruction name that uv invocation.
- Have lym check that the configured rename tool is runnable and report it before the card starts.

Provenance: task `tally-tally-methods`, note `01-rename-word-frequencies.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-394c41 -->
- Ruled by parent on 2026-12-07, on finding F3: Choice (b), as a notice, not a refusal: when rename tools are set and no rename check is, CheckRenameTooling returns a notice naming language.rename_checks, surfaced by begin-batch, recover-batch and Weaver before the first strand. Why: the entry asks lym to check and report before the card starts, and a task body must work without hub config.
<!-- /lym:ruling parent-394c41 -->
