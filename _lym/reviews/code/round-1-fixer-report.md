---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The contract test compares package names, not name@version as proposed, since an offline npm resolves a dependency's range to whatever its cache holds, so a version comparison would fail with no change in the repository.
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: The proposed header line runs past the line-length limit and the comment lint refuses it wrapped, so a shorter sentence says the same; the package doc's twin sentence in doc.go got it too.
---

# Code review round 1 — fixer report

## What changed

- **F1** (`f2fc57ce6`): `testdata/npmlock/sources.txt` replaces `README.md`, `testdata/npmlock/vitest-workspace/` holds the locked project, and `internal/farmlisten/npmlock_integration_test.go` adds `TestNPMLockContract` with the `-record-npm-lock` flag.
  The change description's sentence on the `README.md` now names `sources.txt`, the project and the test.
  - The unverified fact: an offline `npm install --package-lock-only` does succeed from this machine's npm cache. The test passed in tier1.
  - Red check: with `lodash` removed from `packages/halve/package.json`, `TestNPMLockContract` ran and failed for x64 and arm64, each missing the second `lodash`. The fixture was restored.
  - The farm has no `node`, so the test skips there. It ran on this machine with `~/.local/opt/node-v22.23.5-linux-x64/bin` added to `PATH`, since `node` is not on the session's `PATH`.
  - The `-record-npm-lock` branch was not run.
- **F3** (`3a0b718a7`): `fetchFile` wraps `writeWhole`'s error with the file's name and source.
- **F4, F5** (`146ddb23f`): a `null` platform list admits every platform, and `hubNodeArch` names `ppc64`, `mipsel` and `mips64el`. No test added; neither finding is a coverage gap.
- **F6** (`352c3926d`): `FarmDependencyRootName`'s doc names the run preparation.
- **F7** (`b077730f2`, and the `doc.go` commit after it): the file header and the package doc name the run preparation.

Gate: `lym gate test` tier0 over `farmlisten`, `farmserve`, `lymdirs` and `langtable` passed after F3 to F7.
The later F7 comment edits were checked with `go vet ./internal/farmserve`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `farmserve/doc.go` twin of F7: fixed.
- fix-consistency, LOW, change description still cites the removed `README.md`: fixed.
- fix-proposal: no findings.
- fix-affected-set, LOW, `farmserve/doc.go` twin of F7: fixed (same finding as above).

## Disputed

## Deferred

## Rulings
