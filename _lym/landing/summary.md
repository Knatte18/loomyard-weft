# Finalize narrows its gate only for Go and docs changes, never a beam's

Finalize narrowed its landing gate by the Go import graph, whatever files the change touched.
With `--tier0-base` (parent moved) it narrowed tier0, and with `--diff` (parent unmoved) it narrowed every tier.
A test can depend on a change without importing it, by reading testdata, a template, a skill, a config template or another package's files by path.
The import graph does not see such a test, so a narrowed landing could skip it and land faulty code on the parent.
Now a landing narrows only when the narrowing can be trusted, and otherwise runs the gate key's call as it stands, which for the `finalize` key of scope `all` is every tier whole.

## What changes

- `gateslot.Config.NarrowingTrusted(paths)` reports whether a gate narrowed to the scoper's import graph may judge a change of those paths.
  Under the `go` scoper it holds only when every path is a `.go` file outside a `testdata` directory, or a file under `docs/`.
  Every other file breaks it, `go.mod`, `go.sum` and Markdown outside `docs/` included.
  The rule is one row per scoper in a table, and a scoper with no row (`none`, `dotnet`) is never trusted.
- Finalize adds `--diff` or `--tier0-base` only when that rule trusts the landed change.
  The landed change is the diff from the merge base read before the merge-in to the branch head.
- A beam's landing on its parent never narrows.
  Finalize recognises it by its wired beam landing record seam.
- `landingshed.Deps.GateNarrowingTrusted` is the new seam.
  `internal/loomcli` fills it from the gate config, read at each call, for tapestry and darn runs alike.
- The `internal/landingshed` package doc, the `Finalize` doc, the `verifySource` comment in `internal/loomcli/arm.go` and `pattern/PATTERN-gate-slot.md` state the new conditions.

## Design decisions

- The landed change includes the parent commits the merge-in brought.
  A parent commit that touches a non-Go file therefore makes this landing run whole too,
  since those commits reach tier0 through the same narrowed set and need the same trust.
- A `.go` file under `testdata` counts as a non-source file, because tests read such files by path.
- The `--diff` narrowing on an unmoved parent now needs a merge base read before the merge-in, as `--tier0-base` already did.
  Without one, Finalize cannot read the landed change, and the gate runs whole.
- A C# hub loses the `--diff` narrowing at landing.
  Only Go has a row in the per-scoper table, so every other scoper's landing now runs the key's call as it stands.
- The narrowed scope gains no addition for tests that build and run the `lym` binary.
  A change that reaches the binary through a non-Go file already runs whole under the new rule.
- The landing queue's batch gate is left alone; the rules sit in Finalize's scope choice only.
- A failed read of the branch head, the changed files or the gate config is logged, and the gate runs the key's call as it stands.
  The same happens silently when no merge base was read, or when `ChangedPaths`, `TaskHead` or `GateNarrowingTrusted` is unwired.
- A run after the merge, on a schedule, was rejected: it finds faulty code only once it has landed.

## Tests

- `TestConfig_NarrowingTrusted` (tier0) covers Go files with docs, an empty change, a template, Markdown outside `docs/`,
  `go.mod`, a `.go` file under `testdata`, a `docs` directory inside a package, and the `none` and `dotnet` scopers.
- `TestFinalize_ChangeTrustsNarrowing` (tier0) covers a Go-and-docs change read from the kept merge base to the branch head,
  a beam's landing, and a diff read that fails.
- The verify-gate integration test now reads both the scope and the trust from a real gate config under the `go` scoper,
  with rows for a template in the change on an unmoved and on a moved parent, both running whole.
- `landingdeps_verify_test.go` checks that the wired seam reads the gate config.

## To check by hand

- Whether tier0 tests that build and run the `lym` binary are reached by a narrowed scope was not checked.
  `grep -rl testkit/lymbin --include=*.go .` lists the importers, some of which carry `tiergate.Require(t, 0)`.
- No timing was measured.
  A landing that now runs tier0 whole takes as long as a whole tier0 run, about 100 s.

## Merge danger

The change spans `internal/landingshed`, `internal/gateslot` and the `internal/loomcli` wiring;
every landing under any gate config passes through the new rule.

**Door:** two-way
**Blast radius:** landing
