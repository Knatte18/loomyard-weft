# Gate go.mod reads and the comment lint on the hub's language row

The literal scan in `internal/langtable/literalscan_enforcement_test.go` exempted six places as "lym's own Go tooling".
Four of them run on any hub's worktree, so a python or .NET hub hit a Go assumption the scan let through.
They now read the hub's language row, and their exemptions go.

## What changes

**Module path reads.**
Four copies of the go.mod module-path read become one, `impactset.ModulePath`.
`impactset.HubModulePath(row, dir)` reads it only when the row's scope kind is `go-packages`, and reads no file otherwise.
These callers read through `HubModulePath`:

- the webster verify gate's card hint (`websterengine.NewVerifyGate`), and the weaver verify's card hint (`weaverengine` `cardHint`).
  Both read the hub's row from the geometry's existing `GateConfig` reader.
- the landing's failure trace.
  `failuretrace.NewTracer` takes the gate config reader, and the landing wiring hands it the webster geometry's.
  A gate config that does not read is now an error of the trace.
- the gate's failure report (`gatecli.tierFailedRun`), which takes the call's row.

`modulePathOf` leaves `internal/gatecli/tierrun.go`.
Its Go-only callers call `impactset.ModulePath` directly.
These are the go-overlay module read in `gomodule.go`, the budget re-run's package narrowing, and the empty-tier check.
No other go.mod read is left in `tierrun.go`.

**Comment lint.**
`commentlint.Lint` and `LintCommitRange` take the extensions of the files they read, in place of a hard-coded `.go`.
They still scan each file as Go source.
`gateslot.Config.CommentLintExtensions` returns the row's source extensions when the row takes Go's gate extras, and none otherwise.
The comment lint joins the list of steps the `go` extras kind adds.
Every caller hands over that list:

- the verify gate, through a new `shedrecipe.Env.CommentLintExtensions` reader, read at each lint;
- the gate's `comments` lint step;
- `lym loom lint-comments`.

A hub with no gate config names no language, so its comment lint reads nothing.

## Which exemptions stay and why

| Exemption | Outcome |
|---|---|
| `internal/commentlint/` | Removed: the lint runs in every hub's verify gate and now takes its extensions from the row. |
| `internal/failuretrace/` | Removed: the landing's trace runs on every hub and reads go.mod only for a go-packages row. |
| `internal/weaverengine/verify.go` | Removed: the plan-level verify runs on every hub. |
| `internal/websterengine/verifygate.go` | Removed: the webster verify gate runs on every hub. |
| `internal/gatecli/tierrun.go#modulePathOf` | Removed: the function is gone, and its read lives in `internal/impactset/`. |
| `internal/testcover/` | Stays. It serves only `cmd/testtiming`, which times lym's own Go suite and never runs on a hub. Its `Why` now says so. |

`internal/impactset/`'s `Why` now names the go.mod read too.
PATTERN-language-table and `docs/languages.md` now say that the Go tooling exemption covers only tooling that runs on lym's own repository.

## Go-kind exemptions reached outside their kind

The go-kind exemptions for scope, red-first and gate extras were checked for paths that reach them on another kind.
`gatecli/redfirst.go`, `gomodule.go`, `cardtiers.go` and `only.go` are reached only under their kind.
So are `planparser/nestedmodules.go` and `verifypackage.go`, and `planglyph/callercoverage.go`, `typesload.go` and `deleteorder.go`.
Four sites are reached without their kind chosen, and they keep their exemptions in this change:

- `planparser.CheckExportName`, through the parts check, which judges a `.go` unit under the absent plan language;
- `unitDir` in `planparser/targetdirs.go`, through `CardTargetDirs` from the batcher;
- `classifyAmbiguity` in `planglyph/buildenv.go`, which runs ahead of the plan-kind check and falls back safely on non-Go files;
- `impactset.HoldsTierTest` and `TestsUseLymBinary`, reached through tier-command config rather than the go-packages kind.

They are recorded as follow-up note `go-kind-literal-reach`.

## Design decisions

- `HubModulePath` checks the scope kind inside `internal/impactset`, the package that implements `go-packages`.
  So the four callers ask one function rather than branching on a kind each.
- The comment lint belongs to the `go` gate extras kind rather than a new kind.
  It scans comments as Go source, so it can read only Go files.
- `gateTierTags` moves from `internal/loomcli/wiring.go` to `roundgate.go`, beside the new extension source.
  That keeps the ratcheted wiring file shrinking.
  The ratchet entries for `wiring.go` and `tierrun.go` drop to their new counts.

## Tests

- `impactset` `TestHubModulePath`: the module path is read for the go row, and not for dotnet or python.
- `TestTierFailedRun`: a new row shows that a dotnet run reads no go.mod.
- `TestLint_OverARepository`: a new step shows that a file whose extension the lint is not handed is never read.
- The existing comment lint, verify gate, failure trace and failure report tests are updated to the new signatures.
- webster's `TestReadModulePath` is replaced by the `impactset` table.

## Merge danger

**Door:** two-way
**Blast radius:** gate
