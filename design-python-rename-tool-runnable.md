# Implementer prompt tells the agent to rename Python symbols with rope, but nothing provides rope or says how to run it

`python-rename-tool-runnable` · Task · bug, webster, stencil, profiles

Imported from [issue #414](https://github.com/Knatte18/loomyard/issues/414).

## What happened

The webster implementer prompt for a `Rename` card says to run the hub's rename tool from `language.rename_tools`:

> For a Python symbol, rename it with rope from the worktree root, one rope rename per symbol pair.

Rope was installed neither in the system Python nor in the project's environment, and there was no `python` on PATH.
The agent found its own way: `uv run --no-project --with rope python <script>`, which left the project unchanged.

## Why it is abnormal

lym prescribes a tool it neither provides nor checks for.
Each agent that gets a Python rename has to work out how to run it, and one could instead add rope to the project's dependencies or rename by hand.

## What to do

Have the Python rename instruction name a runnable invocation, such as the `uv run --no-project --with rope python` form for a uv project,
or have lym check that the configured rename tool is runnable and report it before the card starts.

Provenance: task `tally-tally-methods`, note `01-rename-word-frequencies.md`.
