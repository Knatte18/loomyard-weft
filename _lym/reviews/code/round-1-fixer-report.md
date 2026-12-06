---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- **F1** (`8c67aa6bd`, `ea7273a92`): `prebuildLym` in `internal/gaterun/prebuild.go` computes the source key again after the binary is stored.
  It indexes only when the second key equals the first, and logs at Info otherwise.
  The `PrebuildLym` doc comment gained the line that a build whose source changed while it ran is not indexed.
  The self-check found the branch untested, so a row `SourceEditedDuringTheBuildIsNotIndexed` was added to `TestPrebuildLymKeyedBySource`:
  its wrapper appends a declaration to the compiled file as the first build starts, and the file is restored before the second prebuild.
  Red-check: with the re-key condition replaced by `if false`, that row failed under `lym gate test --tier 1 ./internal/gaterun -- -run TestPrebuildLymKeyedBySource`, and every other row passed.
  The condition was restored and `git diff` was empty.
- **F2** (`7f6060e16`): deleted `attempt.Stamp = ...` in `internal/farmserve/runner.go`, the `Stamp` field of `gaterun.Attempt` and its use in the `LymBuild` literal of `RunAttempt`.
  In `_lym/landing/summary.md` the farm-stamp sentence is gone and a design-decisions bullet says a farm run builds every time.
  `lym loom validate-description` reported ok.
- **F3** (`7f6060e16`): "a call that runs on this machine reads `git status` once" in `docs/research/README.md`, in `docs/research/speed/test-time-remeasure-2026-12-06/report.md` and in the summary heading, with the farm sentence added to the summary.
- **F4** (`cbbfe3c84`): `TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild` drops only `env` records.
  The commit carries the `Loosened-Check:` trailer the review asked for.
  Red-check: with `-trimpath` removed from the build arguments in `prebuildLym`, the test failed at `test_integration_test.go:1492` and `:1576` under `lym gate test --tier 1 ./internal/gatecli -- -run TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild`.
  The arguments were restored and `git diff` was empty.
- **F5** (`aacff3b4c`): `rewriteTreeIdentity` in `internal/gatecli/detachfixer.go` removes the run's tree file when the marshal or write fails, and logs a removal error other than `os.ErrNotExist`.
  Its doc comment says so.
- **F6** (`dd917f52e`, `518308462`): the `PrebuiltDir` and `FarmPrebuiltDirName` doc comments, and the prebuilt-store paragraph of the `gateslot` package doc, name the source index entries.

Gates: `lym gate test` over `internal/gaterun`, `internal/farmserve`, `internal/gatecli`, `internal/gateslot` and `internal/lymdirs` passed at tier0, and tier1 over `internal/gaterun` and `internal/gatecli` passed.
`lym loom lint-comments --base 4c02f204a82d463e0cb64d77c687c869b22c467a` reported ok.

## Self-check

- fix-consistency, LOW: the `gateslot` package doc did not name the index entries; fixed (`518308462`).
- fix-affected-set, LOW: the same `gateslot` package doc site; merged with the line above, fixed.
- fix-code-correctness, LOW: no test covered the source-changed-during-build branch; fixed with the row above.
- fix-proposal, LOW: an edit made and reverted while the build runs leaves equal keys around a binary of the edited content, so the re-key narrows the window and does not close it; deferred, since closing it needs the build to read a snapshot of the source, which is outside this round's write surface.
- Every other check of the four forks held; none returned an unreported fork.

## Disputed

None.

## Deferred

None of the review's findings.
The fix-proposal fork's LOW above is a limit of the review's own proposal, named in the Self-check.

## Rulings

None.
