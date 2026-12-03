```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the goal point that asks for it, and each goal point to the changes that build it.

**Decisions** (the board entry's goal points; the record has no `Added after Discussion` entries):
- **G1:** rerun a landing gate failure whose only package-level cause is a leaked process, running that package once more, and record it as flaky when the rerun passes.
- **G2:** build, vet and lint failures keep their present handling.
- **G3a:** leave the `fixer commits` clause out, or name the fixer's real commits, when the range is empty.
- **G3b:** when the attempts were spent on an earlier failure that has since been repaired, the halt reason says so.
- **G3c:** decide whether an approved fixer range followed by a new parent merge refills the attempts.

**Per change:**
- **C1** traces to G1. `internal/gateslot/runlog.go` adds `IsLeakedProcessLine`, `leakedOutsideAnyTest`, `RerunTargets` and `failedTargets`, and changes `TierRunFailures` to accept a package that leaked a process.
- **C2** is forced by C1 (G1). `internal/gateslot/tiers.go` lets `FailedTestsCall` run a whole package through the new `tierCallWords`, and `uniqueSorted` becomes generic so it can sort the tiers. The whole-package call is how the rerun runs the package once more.
- **C3** traces to G1. `internal/landingshed/verifygate.go` makes `rerunTestFailure` read its targets through `RerunTargets`, and its doc comment is updated to match.
- **C4** is forced by C1 to C3 (G1). The new rows and `TestRerunTargets` in `failedtests_test.go`, the new row in `verifygate_test.go`, and the tmuxkit test asserting the line `afterRun` prints satisfies `IsLeakedProcessLine`.
- **C5** traces to G3a. `internal/landingshed/finalize.go`'s `endSpent` leaves the clause out when `Baseline == HEAD` or `Baseline` is empty.
- **C6** traces to G3b. `spentGate.repairedEarlier` in `fixerrun.go`, set where `gateAndFix` and `failAsCulprit` (`finalize_batch.go`) end a spent entry, and the reworded `causeAndWayForward`. A new `TestFinalize_GateAndFixer` subtest covers it, forced.
- **C7** traces to G3c and G1. The `landingshed/doc.go` paragraphs and the `gateAndFix` doc comment record that a parent merge onto a let-through fixer change refills no attempt, and describe the leaked-process rerun.
- **C8** is forced. Commits 5ca74cf89 and 190dc3395 rewrap comment lines, and only in files the traced changes already touch.

**Per decision:**
- **G1:** built by C1, C2, C3 and C4.
- **G2:** built by C1. `failedTargets` still refuses a run that is not a tier or guard run, which a test row pins under a vet run; `TierRunFailures` exempts only the leaked-process case.
- **G3a:** built by C5. The diff takes the "leave it out" option the entry offers.
- **G3b:** built by C6.
- **G3c:** built by C7. The decision is "no refill", and the code is unchanged on that path.

**Findings:** none in this lens. Every change traces to a goal point or is forced by one, and every goal point has a change that builds it.

One note outside this lens: G3b says to name the earlier failure "when that is the case". `repairedEarlier` is `rec.Judged != ""`, and nothing clears `Judged` when the fixer later runs on the current failure. So on a resume after a spent `runFixer` end, the halt would still claim the attempts went to an earlier failure (`finalize.go` lines 1389 and 1504; `Judged` is written only at lines 1450 and 1533). That belongs to code-correctness.

Tool calls: none. I created no throwaway repository.
