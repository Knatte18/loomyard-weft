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
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer-report, round 1

## Changes

Commits, in order: `1ff11472f` (F1, F5), `6baaeb3b1` (F3), `f6b0bb8c6` (F6), `1d92c9baa` (F2, F4, F7, F8), `0f07a1477` (self-check).

- **F1:** `appendUnknown` in `internal/heddleengine/store.go` writes the comma before a member only when the trimmed object does not end in `{`.
  `storeWithUnknownKeys` gained entry `d0` whose condition holds only an unknown key, and `UnknownKeysSurviveEdits` asserts it survives save and reload.
  Red-checked: with the guard removed, `TestStore/UnknownKeysSurviveEdits` failed on `Save` with `invalid character ','`.
- **F5:** `Store.Set` carries the old condition's `Unknown` map into the new condition when a glob is set.
  `PartialSetChangesOnlyGivenField` asserts it.
  Red-checked: with the carry-over removed, `TestStore/PartialSetChangesOnlyGivenField` failed with an empty `Unknown`.
- **F3:** the replayer subtest, renamed `FieldsOnlyTheCommitChangedAreApplied`, also replays a commit that sets `when` to `*.ipynb` and asserts the merged entry holds it.
  Red-checked: with the `when` row's `Set` emptied in `replayer.go`, `TestReplayer/FieldsOnlyTheCommitChangedAreApplied` failed.
- **F6:** the glossary's heddle row names three layers.
- **F2:** `grants.yaml` gained the read grant `operator-instructions` on `{lym_config}/heddle.json`.
  `layerFlagUsage` says the operator layer is written from a host shell.
  I put the sentence in the flag usage rather than the `set` Long text, which the preceding commit shortened under the CLI form cap.
  No test in `internal/areaengine` pins the default grant list, so no row was needed.
- **F4:** `layerWarnings` is a method on `*heddleCLI` and warns when `operatorErr` is set; `listCmd` and `getCmd` call it.
  No test was added, since the finding is not a coverage gap.
- **F7:** `heddleCLI` has a `lockWait` field, with zero meaning `heddleengine.DefaultBoltLockWait`, read through `writeLockWait`.
  `saveOutsideBolt` takes the wait.
  `OperatorEntryRendersOnlyWhereTheRepositoryTracksItsGlob` holds the operator lock, runs `set --layer operator`, and asserts the refusal "stayed locked" and the operator file unchanged.
  Red-checked: with the `!acquired` refusal disabled, `TestHeddleCLI/OperatorEntryRendersOnlyWhereTheRepositoryTracksItsGlob` failed.
- **F8:** deleted the `--when-tracks "[x"` refusal line from that subtest.

Gate results after the last edit: `lym gate test` tier0 on `./internal/heddleengine` and `./internal/areaengine` passed; tier1 on `./internal/heddlecli` passed, 19 of 19.
`lym loom lint-comments` reports no finding.

## Self-check

Forks: fix-code-correctness, fix-consistency, fix-proposal, fix-affected-set; every one returned a report.

- fix-code-correctness: no findings.
- fix-affected-set: no findings.
- fix-consistency, LOW: `saveLocked` still waited `DefaultBoltLockWait` while `lockWait` is documented for every write. Fixed with `c.writeLockWait()` in the wait and the message.
- fix-consistency, LOW: the `operatorErr` field comment and the `wire` doc comment omit the new warning. Fixed.
- fix-proposal, MEDIUM, F2: a Landlock path rule binds the inode, and `fsx.AtomicWrite` renames a new file over `heddle.json`, so an operator write after the area starts may end the grant until the next start. Deferred, see below.
- fix-proposal, LOW, F2: no test pins the default grant names. Not fixed: the rubric excludes a single-key test, and `grants_test.go` already lacks `machine-record`.
- fix-proposal, LOW, F5: a newer binary's condition key may qualify the old glob. Disputed, `every fix worse`: dropping the keys is the defect F5 names, and the case is hypothetical; evidence `internal/heddleengine/condition.go:19`.

## Disputed

- F5 fork finding (LOW), ground `every fix worse`: the alternative to carrying the unknown keys is dropping them, which loses data a newer binary wrote (`internal/heddleengine/condition.go:19` states they are written back). Not a review finding, so it takes no entry in the frontmatter.

## Deferred

- F2, fork finding (MEDIUM): whether the grant survives an operator write needs a decision.
  The file grant may stop working after `fsx.AtomicWrite` replaces the file, and unverified: how the area's confinement opens a file path rule, by inode or through its directory.
  The other choice is a read grant on `{lym_config}`, which exposes every other file there.
  The parent or operator picks the grant shape: file grant with a restart after an operator write, or a directory grant.
  The review's own unverified note on a file created after the area starts is the same limit.

## Rulings

None.
