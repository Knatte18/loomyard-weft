# Read the language row where code runs on any hub's worktree

Code that runs on any hub's worktree no longer assumes `go.mod` or `.go` files.
The literal scan's exemption for "lym's own Go tooling" now covers only code that runs on lym's own repository.

## What changes

Each place the scan exempted as "lym's own Go tooling" was checked for where it runs.
Five of them run on any hub's worktree, so they now read the hub's language row and lose their exemption:

- The comment lint (`internal/commentlint`) takes the extensions of the source files to read.
  It scans their text as Go source, so only a hub whose row takes Go's gate extras hands it any.
  A hub on any other row lints no file.
  `Lint` and `LintCommitRange` gain an `extensions` parameter.
  The new `Config.CommentLintExtensions` in `internal/gateslot` returns the row's source extensions for a Go-extras row and none otherwise.
- The verify gate (`internal/loomshed`) reads those extensions at each lint, through a new `shedrecipe.Env.CommentLintExtensions`.
  `NewVerifyGate` takes the reader, and a nil reader lints no comments.
- `lym loom lint-comments` and a `--gate` key's `comments` lint read the same extensions.
  A clean answer that read no file says so: the command's envelope carries a `linted` field, and the gate prints a line.
  A hub with no gate config reads none.
  An unreadable gate config is an error.
- The module path read for the card hint (`internal/weaverengine/verify.go`) and the verify gate's failure hint (`internal/websterengine/verifygate.go`)
  goes through `impactset.HubModulePath`.
  It reads `go.mod` only when the row narrows its gate to Go packages.
  Both files' own `readModulePath` copies, which read `go.mod` unconditionally, are gone.
- The failure trace (`internal/failuretrace`) does the same.
  `NewTracer` takes the gate config source and no longer reads `go.mod` unconditionally.
- `tierFailedRun` in `internal/gatecli` takes the hub's row and reads the module path through `HubModulePath`.

`internal/impactset` gains `ModulePath`, which reads a directory's `go.mod`, and `HubModulePath`, which gates that read on the row.
`modulePathOf` in `internal/gatecli/tierrun.go` is removed.
Its remaining callers sit on the Go tier path and call `impactset.ModulePath` directly.

The scan's `internal/impactset/` exemption now also covers the `go.mod` reads of the go kinds.
`docs/languages.md`, `docs/overview.md`, `internal/gateslot/template.yaml` and `pattern/PATTERN-language-table.md` state the narrower exemption and the comment lint's reach.

## Fewer fixture builds in `internal/loomcli`'s smoke tests

The change touches `internal/loomcli`, whose test run sat at its time limit on a loaded machine.
Two test-only changes cut its fixture work without dropping an assertion:

- `newWiredPairFixture` copies a `hubforge` template built once per test binary,
  instead of building a hub, seeding its config and pushing a new pair for each test that uses it.
  The bad-reed-config template shares the same builder.
- `TestLoomResumeReconcilesTheHubConfigBeforeArming` is now the first step of `TestLoomFailedReedUpRefuses`.
  The go-driver, llm-driver and wrong-parent seed cases take turns on one pair instead of three, each replacing the seed before it.
  Their test time went from about 18s to about 6s, since only the first verb on the pair pays the hub reconcile.

## Exemptions that stay

- `internal/testcover/` stays.
  Its only caller is `cmd/testtiming`, which measures lym's own per-test coverage and runs only on lym's own repository.
  Its `Why` now says so.
- `internal/impactset/` stays, as the package that implements the go-packages scope kind and holds the go kinds' `go.mod` reads.
- The scope kinds' packages and `internal/testkit/` stay unchanged.

The rest of `internal/gatecli/tierrun.go` holds no other `go.mod` read.
The remaining `go.mod` reads there (`runModules`, `narrowToPackages`, `goModuleOf`) are reached only by the Go-packages scope and the Go-only tier paths,
so a python or C# hub never reaches them.

## Design decisions

- The comment lint scans `//` comments, so it is tied to Go's gate extras rather than to a new row field.
  A python row's comments are not read until a lint for them exists.
- `HubModulePath` returns `""` for a non-Go row rather than an error, so callers that map import paths to directories degrade to "no module" as they did with no `go.mod`.
- Where a gate config cannot be read, the card hint and the verify gate's module path fall back to `""`, which only loses the hint.
  The trace and the comment lint report the error instead.
- `internal/loomcli`'s run time depends mostly on machine load: the same tree ran in 75s on a quiet machine and 100–160s on a busy one.
  Further cuts would drop coverage, so the package's time limit in the hub's test config was raised to 150s instead.

## To check by hand

- The `lym loom lint-comments` envelope on a hub with no gate config answers clean with a `linted` note.
  A reviewer may prefer an error there.
- A `--gate` key that lists `comments` on a non-Go row prints a "read no file" line, and its comments step reports no finding.
  Whether that should fail instead is open.
- The Go kinds' sites (scope, red-first, plan and gate extras) are reached only when that kind is chosen.
  No test pins that a python or C# hub never reaches the go kinds' `go.mod` reads.

## Merge danger

The change reinterprets no stored config and deletes no data, so a revert undoes it.

**Door:** two-way
**Blast radius:** gate
