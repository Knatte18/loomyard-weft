# Read go.mod and Go comments only on hubs whose language row says Go

The tier0 literal scan in `internal/langtable/literalscan_enforcement_test.go` exempted several places as "lym's own Go tooling".
Several of them run on any hub's worktree, so on a python or C# hub they read a `go.mod`, or linted `.go` files, as a Go assumption the scan let through.
This change finds where each exemption runs and moves the ones that run on any hub onto the hub's language row.

## What changes

- The module path read from `go.mod` now goes through `impactset.HubModulePath(row, dir)`.
  It reads the file only when the row's scope kind is `go-packages`, and answers `""` for any other row.
  `impactset.ModulePath(dir)` is the unconditional read for code already inside a Go-only path, such as `goModuleOf` and `runModules` in `internal/gatecli`.
  Both use `modfile.ModulePath` in place of the hand-rolled line scans they replace.
- The three hand-rolled `go.mod` readers are gone: `readModulePath` in `internal/weaverengine/verify.go`,
  `readModulePath` in `internal/websterengine/verifygate.go` and `modulePathOf` in `internal/gatecli/tierrun.go`.
  The weaver card hint, the webster verify gate, the failed-run report in `internal/gatecli` and `failuretrace.NewTracer` take the module path from the row.
  A gate config that does not read gives no module path in the first three, where the hint and the report degrade to no path,
  and is an error in `failuretrace.NewTracer`, which now takes a gate-config reader.
- `internal/commentlint` no longer assumes `.go`.
  `Lint` and `LintCommitRange` take the extensions of the source files to read, and an empty list reads none.
  `gateslot.Config.CommentLintExtensions` answers the row's source extensions when the row takes Go's gate extras, and none otherwise.
  The comment lint is now one of the Go gate extras, so the gate's `comments` lint step, the verify gate of the loom and darn runs and `lym loom lint-comments` all read it from the row.
  On a hub that takes no Go extras, `lym gate test` prints a line that the `comments` step read no file,
  and `lint-comments` answers clean with a `linted` field saying so.
- `docs/languages.md`, `docs/overview.md`, `pattern/PATTERN-language-table.md` and the `ExtrasGo` and `goExtrasByKind` comments state the comment lint as a Go extra.

## Exemptions that go and stay

Gone from `literalExemptions`: `internal/commentlint/`, `internal/failuretrace/`, `internal/weaverengine/verify.go`,
`internal/websterengine/verifygate.go` and `modulePathOf` in `internal/gatecli/tierrun.go`.
Each ran on any hub's worktree: the implementers' verify runs in every run of every hub, and a failure trace reads whatever a gate run failed on.

Stays:

- `internal/testcover/`, now with the reason "the per-test coverage of cmd/testtiming, which runs only on lym's own repository".
- `internal/impactset/`, whose reason now also covers the `go.mod` reads of the go kinds and the go-json tier counter.
  The `go.mod` read itself moved here, behind the row check.

The one `go.mod` read left in `internal/gatecli/tierrun.go` is `runModules`, through `impactset.ModulePath`.
`narrowToPackages` in `internal/gatecli/budget.go` and `goModuleOf` in `internal/gatecli/gomodule.go` read it the same way.
`goModuleOf` is reached through the red-first table entry `RedFirstGoOverlay`, so only a row that chooses that kind gets there.
`runModules` and `narrowToPackages` carry no row check:
they are unconditional reads inside the tier-counting and budget path, which reads a missing `go.mod` as no module.
Nothing in this change guards them by row, and a reviewer should confirm that is acceptable.
The other go-kind exemptions (scope, plan and the rest of gate extras) are changed by no code here.
The scope, red-first and plan kinds' reach was read from their registries and not pinned by a new test.

## Test changes

The smoke tests in `internal/loomcli` and `internal/testkit/envkit` now copy the smoke pair from a template.
The tests that pass the new extension list and gate-config reader are updated to match.
`internal/impactset/modulepath_test.go` covers the two module path readers.

## To check by hand

- Run a verify, a failure trace and `lym loom lint-comments` on a python or C# hub worktree that carries a stray `go.mod`.
  They should name no Go module and lint no file.
  No test runs these three on a hub of another language with a stray `go.mod`, and no such hub was run.
  Tests cover the row check in `internal/impactset/modulepath_test.go` (dotnet and python rows), a dotnet row in `TestTierFailedRun`,
  and an extension list that excludes the file in the comment lint's integration test.
  `TestNewTracer` passes an empty config and no other language.
  The weaver card hint and the webster verify gate have no test with a non-Go row.

## Merge danger

**Door:** two-way
**Blast radius:** gate
