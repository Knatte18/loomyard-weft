---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The cost re-run shares one run with the time budget re-run, not a second call of the re-runner, which on the farm would reuse a lease for a third run. A CPU rise also stands when the re-run lands on another machine, where its time does not compare."
  - id: F4
    disposition: fixed-differently
    reason: "As proposed, with RecordMeasurements replaced by KeepMeasurement and SettleMeasurement. Added: a raise drops the raised packages from its task's pending measurement, and a landing ends the task's rise even when its measurement lacks the package."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed flag list also needed covermode, coverpkg and coverprofile, which each switch coverage on."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "Besides a leading . or /, the raise refuses a name that is a directory of the worktree, such as internal/gatecli, which the proposed check accepted."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

## What changed

- F1: a tier with no baseline is judged against the lowest tier that covers it (`baselineOf` in `internal/gatecli/ratchet.go`).
- F2: a finalize run keeps no cost for a package with a missing-program skip, and none at all when it skipped watched tests.
- F3: the sleep floor and the lowering threshold are `gateslot.SleepSlack`, and a touched package past its baseline runs once more.
- F4: a passing finalize call keeps a pending measurement, and `recordLanding` settles it through the new `Deps.SettleBaselines`.
  A queue batch passes its members' slugs.
  `recordLanding` moved to `internal/landingshed/finalize_record.go` and two landing seams to `internal/loomcli/landingrecords.go`,
  which keeps both older files within the file-length ratchet; the two ratchet entries are lowered.
- F5, F12: costkit leaves an inherited trace target alone and prints no cost line when it cannot count git calls.
  `go run ./cmd/testtiming -resources -pkg ./internal/gitkit -tags tier1` lists git processes again.
- F6: `costkit.DiscountBuild` takes a finished build's CPU time off the run, at the three sites the review named.
- F7: the budget stop and advice name the cost baseline and `lym gate baseline raise`.
- F8, F13, F14, F15, F16, F17: as the findings describe.
- F9, F10: one live rise per task, and `raised_by` on a baseline a rise set.

## Red checks

Each was run through `lym gate test --tier 0` with its code broken, and failed; the code was then restored.

- `TestBudgetJudgment`, the covering-tier row: no cost notice with the covering lookup removed.
- `TestBudgetJudgment`, the re-run-within row: a cost finding with the confirmation removed.
- `TestBudgetJudgment`, the skip row: a lowered baseline with the skipped package kept.
- `TestBudgetJudgment`, the three rows that expect a cost re-run: no re-run targets with the re-run removed.
- `TestBudgetJudgment`, the other-machine row: no finding with the CPU carve-out removed.
- `TestPackageBaselines`: the pending step fails when keeping also settles, the sleep subtest with the slack removed,
  and the `raised_by` steps with the field unset.
- `TestPackageBaselines`, the second-raise steps: first passed with the defect in place.
  The later raiser now lands first, and the step then failed.
- `TestPackageBaselines`, the landing with no measurement: the next landing set no baseline with the fix removed.
- The reworded budget-stop expectations in `internal/loomshed`, `internal/websterengine`, `internal/landingshed`
  and `internal/weaverengine`: each failed with the old wording.

No test was added for F5, F6, F8, F12, F13 or F14.
No test drives the call from a landing to `Deps.SettleBaselines`.

## Bounds left standing

- F3: that `SleepSlack` covers sleeps correlated across parallel tests is not verified; the re-run is there for that.
- F6: how much a build's CPU time varies between runs was not measured.
- F4: a later passing finalize call replaces its task's pending measurement,
  so a tier it carried is not lowered at that landing.
- F4: a finalize call in a worktree with no task keeps a measurement that no landing settles.
- F2: a package whose tests always skip for what the host lacks gets no baseline there, after a raise too.

## Self-check

- fix-code-consistency, MEDIUM, `PATTERN-sole-parsers` named the removed writer: fixed.
- fix-code-consistency, MEDIUM, the `package_count_margin` template comment on when a baseline is set: fixed.
- fix-code-consistency, LOW, the report section of `internal/gatecli/doc.go` said one stated rise: fixed.
- fix-code-consistency, LOW, the budget-only comment in `internal/landingshed/verifygate.go`: fixed.
- fix-code-consistency, LOW, the header and a row name of `budget_test.go` said a run folds its costs: fixed.
- fix-code-consistency, LOW, a second task's live rise went unsaid in the package doc and the raise help: fixed.
- fix-code-correctness, MEDIUM, a landing did not end a rise its measurement lacked: fixed.
  The replacement of a pending measurement by a narrower one stays, listed under the bounds.
- fix-code-correctness, LOW, a re-run on another machine dropped a CPU rise: fixed.
- fix-proposal, LOW, F13 accepted a bare relative path: fixed.
- fix-proposal, LOW, F8 missed the coverage flags: fixed.
- fix-proposal, LOW, the same CPU drop as above: fixed with it.
- fix-proposal, LOW, a raise of an always-skipped package loses its baseline: fixed by stating the bound in the package doc.

## Disputed

## Deferred

## Rulings
