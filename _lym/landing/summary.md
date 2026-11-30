# Fix stale engine, help and Publish text in docs, CLI help and comments

Text only: a doc bullet, two cobra help strings and Go comments no longer matched the code.
No behavior changes.

- `docs/overview.md`, execution-stack section: the provider-invariant bullet said `shuttle` runs Claude and that another engine is no priority, while Codex is a registered engine.
  It now says each agent runs through an engine from the registry, picked by `shuttle.engine` or per run by a model-spec naming one.
- `lym --help`: the long text called `lym` the CLI for a task tracker.
  It now describes Loomyard as a multi-agent orchestration system.
- `lym loom run --help`: the list of rows that spawn an agent left out `Webster`.
  It now names `Webster` and introduces the list with "among them", so it does not claim to be complete.
- Comments in `internal/loomcli` and `internal/shedrecipe`, tests included, no longer present `Publish` as an existing row of the product or `NewPublish` as a constructor.

Test data in `internal/loomcli` that uses `Publish` as an arbitrary row name is unchanged, and so are the comments describing that data.
The bootstrap bullet of `docs/overview.md` still calls the `llm` driver a Claude strand, on purpose.

## To check by hand

- Test comments in `internal/shedrecipe/entries_simple_test.go`, `internal/loomcli/rownotice_test.go` and `internal/loomcli/wiring_test.go` described a `Publish` row or `NewPublish` as existing.
  They now name `ParentAlign`.
  Confirm that no comment in the two packages still presents either as part of the product;
  comments on test data that uses `Publish` as an arbitrary row name, as in `internal/loomcli/landingdeps_test.go`, stay.
- The comment in `internal/loomcli/wiring.go` on why `Env.Landing` is left unfilled must name every constructor that opens its fabric pair eagerly.
  It now names `NewParentAlign` and `NewFinalize`.
- Mentions of `Publish` outside those two packages are not touched, for example the `verify` help text in `internal/webstercli/verify.go` and a comment in `internal/loomshed/webster.go`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
