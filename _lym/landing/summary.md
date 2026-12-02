# Finalize narrows its gate only for Go and docs changes, never a beam's

Finalize narrowed its landing gate by the Go import graph, whatever files the change touched.
With `--tier0-base` (parent moved) it narrowed tier0, and with `--diff` (parent unmoved) it narrowed every tier.
A test can depend on a change without importing it, by reading testdata, a template, a skill, a config template or another package's files by path.
The import graph does not see such a test, so a narrowed landing could skip it and land faulty code on the parent.

## What changes

- `gateslot.Config.NarrowingTrusted(paths)` reports whether a gate narrowed to the scoper's import graph may judge a change of those paths.
  Under the `go` scoper it holds only when every path is a `.go` file outside a `testdata` directory or a file under `docs/`.
  Every other file breaks it, `go.mod`, `go.sum` and Markdown outside `docs/` included.
  The rule is a row per scoper in a table. A scoper with no row (`none`, `dotnet`) is never trusted.
- Finalize adds `--diff` or `--tier0-base` only when that rule trusts the landed change.
  The landed change is the diff from the merge base read before the merge-in to the task head.
  Otherwise it runs the gate key's call as it stands, which for the `finalize` key of scope `all` is every tier whole.
- A beam's landing on its parent never narrows. Finalize knows it is a beam's landing when its beam landing record seam is wired.
- `landingshed.Deps.GateNarrowingTrusted` is the new seam. `internal/loomcli` fills it from the hub's gate config, read at each call, for tapestry and darn runs alike.
- The `internal/landingshed` package doc and `PATTERN-gate-slot` state the new conditions.

## Design decisions

- The landed change includes the parent commits the merge-in brought.
  So a parent commit that touches a non-Go file makes this landing run whole too.
  Those commits reach tier0 through the same narrowed set, so they need the same trust.
- A `.go` file under `testdata` counts as a non-source file.
  Tests read such files by path, so the import graph does not see them.
- The `--diff` narrowing on an unmoved parent now needs a merge base read before the merge-in, as `--tier0-base` already did.
  Without one, Finalize cannot read the landed change, and the gate runs whole.
- A C# hub loses the `--diff` narrowing at landing.
  The rule is keyed per scoper, and only Go has a row, which matches the decision that only a change of Go files keeps the narrowed scope.
  `--tier0-base` already ran whole under every scoper but `go`.
- Tests that build and run the `lym` binary need no addition to the narrowed scope.
  Every test that imports `internal/testkit/lymbin` sits in tier1 or higher, so tier0 holds none of them.
  The tier0 files that name `lymbin` hold it only inside fixture source text.
- The queue's batch gate is unchanged. It never narrowed, so the new rules belong to Finalize's scope choice alone.
- A failed read of the task head, the changed files or the gate config is logged, and the gate runs whole.

## Tests

- `TestConfig_NarrowingTrusted` (tier0) covers the rule's rows:
  Go files with docs, an empty change, a template, Markdown outside `docs/`, `go.mod`, a `.go` file under `testdata`, a `docs` directory inside a package, and the `none` and `dotnet` scopers.
- `TestFinalize_ChangeTrustsNarrowing` (tier0) covers Finalize's decision:
  a Go-and-docs change read from the kept merge base to the task head, a template beside Go files, a beam's landing, no merge base read, and a diff read that fails.
- `TestFinalize_NarrowsTheGateToTheDiff` (tier1) now reads both the scope and the trust from a real gate config under the `go` scoper.
  It adds a row with a template in the change for an unmoved parent and for a moved one, and both rows run whole.
- `TestLandingDeps_VerifyCommandReadsPlanAtCallTime` checks that the wired seam reads the hub's gate config.

No timing was measured. A landing that now runs tier0 whole takes about as long as the whole tier0 run before this change.

## Merge danger

A wrong rule either lets a narrowed landing miss a test again or makes every landing run its gate whole.
Reverting the commit restores the old narrowing, and no record or config format changes.

**Door:** two-way
**Blast radius:** landing
