---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The code change is made as proposed. The proposed new test row, asserting that a write of another beam key succeeds, was not added: a successful write commits the seeded file in the shared Bolt checkout, and restoring it left the checkout dirty and failed later subtests. The leftover entry is instead part of the existing refused-entry row, where it sorts first."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed wording says unconditionally that the prompt names the beam's stop button, but the stencil renders that clause only for a beam's orch. The doc states the hub half for every relaunch and the beam half for a beam."
  - id: F5
    disposition: fixed
---

## Changes

- **F1** (`3e21b103f`, `e21761fc1`): `internal/dobbyengine/autonomycells.go` skips an override of the removed `deploy` row in both the lookup and the write check.
  Facts the fix left unverified: the lookup's rows are in `internal/dobbyengine/autonomycells_test.go`, and the write check's rows are in `internal/configcli/configcli_integration_test.go`.
  Red-checked with `removedAutonomyRows` emptied:
  `TestLookupAutonomyCells/ReadsBeamAndBoltFilesNearestFirst` failed on two refused entries where one was wanted,
  and the `TestConfigOverRealHub` refused-entry row failed because the error named `deploy@full` instead of the allowed verdicts.
  The change description now says that a leftover override is ignored.
- **F2** (`f4d30cff7`): deleted every item the finding names.
  `pluginsDirName` moved to `claudeengine/usersetup.go`, since other files of that package use it.
  The `open` and `read` parameters of `readDotEnv`, `readRecordedAnchor` and `anchorRelOrRoot` went too, as every caller passed the plain `os` function.
  The unverified fact holds: no test outside those packages called `NamedWorktreeThrough` or `BuildThrough`.
- **Test-only code guard** (`51c8c976a`, not a review finding): the guard failed on `shortcutcli.Load`,
  whose production caller this branch had removed. Its earlier allowlist entry is restored.
- **F3** (`ede579c02`): the peer doc states the pidfd-poll refusal. The line after it already covers a kernel with no pidfd.
- **F4** (`8a999b4e2`, `1a53aaa51`): the `orchcli` doc names both stop buttons.
- **F5**: blast radius is `hub`; `lym loom validate-description` reports no finding.

**Commit split.** `3e21b103f`, the F1 commit, also holds F2's four `hostinstall*.go` deletions, which were already staged.
That commit alone does not build, since `pluginsDirName` is redeclared only in `f4d30cff7`.
The branch tip builds. History was not rewritten.

**Gate.** `lym gate test --tier 1` over the changed packages and `cmd/lym` passed,
and again over `internal/dobbyengine` and `internal/orchcli` after the self-check edits.

## Self-check

- fix-code-correctness, LOW, a new override of the removed row is accepted and ignored: fixed differently.
  The write check sees only the stacked files and cannot tell a new write from a leftover, so the behaviour stays
  and the doc comment now states it (`e21761fc1`). Refusing it would need a removed-row case on the config write path.
- fix-code-correctness, LOW, the `orchcli` doc names the beam's stop button unconditionally: fixed (`1a53aaa51`).
- fix-proposal, LOW, new writes of the removed row: duplicate of the first line.
- fix-proposal, LOW, `orchcli` doc condition: duplicate of the second line.
- fix-code-consistency, MEDIUM, the F1 commit holds F2's deletions and does not build: deferred.
  Closing it needs a history rewrite, which this session may not do; see **Commit split**.
- fix-code-consistency left unchecked: further area-only survivors behind a nil or default seam, beyond the symbols F2 names.

## Disputed

## Deferred

- The self-check's commit-split finding above: the commit `3e21b103f` stays unbuildable on its own unless the run's parent has the history rewritten.

## Rulings
