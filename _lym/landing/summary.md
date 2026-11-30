# Fix stale engine, help and Publish text in docs, CLI help and comments

Four texts still described the code as it was before engines became pluggable and before the `Publish` row was removed.
This change brings them in line; no behavior changes.

- `docs/overview.md`, execution stack, the provider-invariant bullet:
  it said shuttle runs Claude and that another engine is no priority,
  while the engine registry holds Codex as well.
  It now says shuttle runs each agent through an engine from its registry,
  picked by `shuttle.engine` or per run by a model-spec.
- `lym --help` called `lym` the CLI for a task tracker.
  It now describes Loomyard as a multi-agent orchestration system that takes a task from a written request to a merged change,
  matching the overview's opening.
- `lym loom run --help` listed the rows that spawn an agent and left out `Webster`.
  It now names `Webster` among them and presents the list as examples rather than the full set.
- Comments in `internal/loomcli` and `internal/shedrecipe`, test files included, named the removed `Publish` row or `landingshed.NewPublish`.
  They now name what exists:
  the landing rows or their constructors, with `NewParentAlign` and `NewFinalize` as the ones that open their fabric pair eagerly.

## Design decisions

- The `lym loom run` row list stays a short list of examples rather than every agent row of every recipe,
  so a new agent row does not make it stale again.
- `docs/research/overview-and-loom-help-stale.md` records these four items as seen and left unchanged on its date;
  it is a dated research note and is left as written.

## Merge danger

**Door:** two-way
**Blast radius:** docs
