---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence opens with `Only a clean merge survives`, which is false for a hand-resolved merge made before the report, so the line now states the rule for a merge-in made after the report only."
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
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

## Changes

- **F1:** `AddedFilesInCommits` takes `exclude` commits, and the secret file check passes the parent branch's tips.
  When the parent branch cannot be resolved, the wider range applies.
- **F2, F3:** the recipe spec drops the choice of implementer, and the driver guide names no removed verb.
- **F4:** the listed sites are reworded, including the conflict-record heading and the `bind-count-mismatch` text.
  The same wording is also gone from the other `batcher` comments, the `batcher` template comments,
  the `verify-module-wide` finding text, several `planglyph` comments and `preflight.go`.
  The `fork_messages` config key keeps its name.
- **F5:** both failed-stop paths, in `runBatch` and in `resumeAttempt`, now use `failedStopCause`.
- **F6:** the secret file check runs first in `checkRecordable`.
- **F7:** `StartBase` and the `base` parameter are deleted.
  The commit carries a `Loosened-Check` line for the removed subtest.
- **F8, F9:** the change description names the ten tests and states the two facts correctly; `lym loom validate-description` passes.
  The ten tests passed when run by themselves on the final tree.
- **F10 to F13:** fixed as proposed.

Red checks, each with its code broken and then restored:

- `TestNewGit_ReadsARepository` (tier 1) failed with no tips excluded: `.env b.txt p.env` listed.
- `TestRun`, row `UncommittedLeftover` (tier 0), failed with the secret check skipped on a dirty tree: a second strand started.
- `TestRun`, row `FailedStop` (tier 0), failed with the old `runBatch` condition: the reason lacked the secret file.
- `TestRun_Resume/RecordedOutcomeStrandIsStoppedFirstAndAFailedStopStartsNothing` (tier 0)
  failed with the old `resumeAttempt` return: the reason lacked the secret file.

## Self-check

- fix-code-correctness, LOW, `resumeAttempt` still dropped the secret cause on a failed stop: fixed.
- fix-code-consistency, LOW, `preflight.go` still said "each implementer's batch profile": fixed.
- fix-proposal, LOW, the same `resumeAttempt` gap: merged with the correctness finding, fixed.
- fix-proposal, LOW, the driver guide's opening clause claimed more than the code does: fixed.

## Disputed

## Deferred

No finding is deferred.

Two things outside the findings, for the parent:

- A tier 1 run over the changed packages passed every test but reported cost budget findings for `internal/fabriccli` and `internal/gitrepo`.
  The gate says this branch lacks the landings that set those baselines, `32629d6916b0` and `2952f3fa8723`,
  and names merging the parent branch as the way forward.
  This round did not merge.
  The `--guards` calls the commits rest on passed.
- An attempt that reports FAILED or is lost after committing a secret file still climbs to the next model,
  because only a recordable attempt runs the check.
  The batch is still never recorded with the secret.

## Handed to the parent

## Rulings
