---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/warpforward.go:43
    summary: HeadOnOrigin spells the tracking ref as a repeated "refs/remotes/" literal instead of the package's named constant originRefPrefix, breaking PATTERN-code-conventions' named-constant rule
    fix: "In internal/fabricengine/warpforward.go, HeadOnOrigin, replace `f.code.IsAncestor(head, \"refs/remotes/\"+originRemoteName+\"/\"+branch)` with `f.code.IsAncestor(head, originRefPrefix+branch)`. originRefPrefix is the unexported constant `\"refs/remotes/\" + originRemoteName + \"/\"` declared in internal/fabricengine/replay.go:227, in the same package fabricengine, and already used the same way in originreads.go and originreconcile.go."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/fixerrun.go#spentGateOf
    summary: A gate call whose only failure is a lint step (a hub with no tier, or a call that planned none) reads as having run no test, so the spent halt sends the reader after a config cause when the task branch needs the fix
    fix: "In internal/landingshed/fixerrun.go, spentGateOf, set ranNoTest only when the log also holds no failure report: compute `reported := slices.Contains(strings.Split(string(content), \"\\n\"), gateslot.FailureReportHeader)` (gateslot is already imported; add \"slices\" to the imports) and set `gate.ranNoTest = !failed && !tierRan && !reported`. The report lists every failed tier, vet, guard, build and lint run (internal/gatecli/failurereport.go), so a lint-only failure keeps the old way forward. Unverified: whether a call refused before any run, such as one whose gate config would not load, prints the report header with no runs listed. Read internal/gatecli where a refused call ends before relying on it, and if it does print the header, test for a report that lists at least one run instead. Add one row to TestFixerRun_Outcomes whose verify log holds only a failure report listing a `lint comments` run and no tier line, asserting the halt keeps \"fix the failure on the task branch\". Also update spentGate.ranNoTest's field comment to name the failure report."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battenshed/land.go#deploy
    summary: The deploy run again after a failure writes to the same log path, which RunDeploy opens with os.Create, so the first failed deploy's output is lost
    fix: "In internal/battenshed/land.go, deploy, give the second RunDeploy its own log path: declare a named constant beside deployLogFileSuffix, such as `deployRetryLogFileSuffix = \"-retry\" + deployLogFileSuffix`, build `retryLogPath := filepath.Join(p.scratchDir, p.name+deployRetryLogFileSuffix)`, and pass it to the second RunDeploy call. The wayForward built after the retry names the log of the deploy whose result it reports, the retry's log when the deploy ran again. Update the land_test fake's log-path check, which accepts any path under scratchDir, only if it rejects the new name."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1917
    summary: The overview's account of the Land row still goes straight from the clean-prime wait to the deploy, with no push request, no wait for origin to hold the landed tip and no deploy retry
    fix: "In docs/overview.md, after the line \"It waits up to 10 min for the prime's tracked files to be clean.\", add lines saying that before a deploy Land asks the prime's landing pusher to push at once and waits up to 10 min for origin's parent branch to hold the landed tip. A tip still missing then halts Land. A deploy that fails while origin still lacks the tip runs once more after the push. Keep one sentence per line."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/fixer.go:53
    summary: Two comments still say a failing gate always leaves a landing failure record, but a failed verify that writes none now removes the earlier one
    fix: "In internal/landingshed/fixer.go:53, change the FailureRecordPath comment to \"FailureRecordPath is the landing failure record of the gate that failed; empty when the last verify wrote none.\" In internal/landingshed/finalize.go:1304, change \"A passing gate removes the landing failure record and a failing one writes it.\" to \"A failing gate writes the landing failure record, and a verify that writes none, a passing one included, removes it.\""
---

### [BLOCKING] HeadOnOrigin repeats the tracking-ref literal instead of using originRefPrefix

**Location:** `internal/fabricengine/warpforward.go:43`
**Issue:** `PATTERN-code-conventions` requires one named constant for a name or path that can go stale, never a repeated literal. The package already declares `originRefPrefix` (`internal/fabricengine/replay.go:227`) for exactly this prefix, and the new method spells it out again.

### [MEDIUM] A lint-only failure reads as a gate call that ran no test

**Location:** `internal/landingshed/fixerrun.go#spentGateOf`
**Issue:** `ranNoTest` is `!failed && !tierRan`, and it counts only tier and build summary lines. A lint step prints neither line. `internal/gatecli/doc.go` says a hub with no tier runs only the key's lints, and that a lint finding is a failed run labelled `lint <name>`. Such a failure halts as "failed before it ran any test", and its way forward sends the reader to mend a config cause when the task branch needs the fix. The board entry asks for a way forward that fits the failure, and this case gets the wrong one.

### [LOW] The deploy retry overwrites the first deploy's log

**Location:** `internal/battenshed/land.go#deploy`
**Issue:** `RunDeploy` creates the log with `os.Create` (`internal/battencli/land.go`), and both deploy runs pass the same `logPath`. Only a Warn line records that the first deploy failed. If the second wait then ends Stuck, the reason never says that a deploy ran and failed.

### [LOW] docs/overview.md describes Land without the push wait

**Location:** `docs/overview.md:1917`
**Issue:** The overview lists Land's steps as pull, clean-prime wait, deploy and prune. The diff updated `internal/battenshed/doc.go`, but the overview's account of the same row omits the wait for origin, its bound and the deploy retry.

### [LOW] Two comments still say a failing gate writes the record

**Location:** `internal/landingshed/fixer.go:53`
**Issue:** `FailureRecordPath` says it is "empty before any gate has failed", and `finalize.go:1304` says "a failing one writes it". After this diff, a failed verify that writes no record removes the earlier one, so both comments describe the old behaviour.

## Rejected

- A failed removal in `clearFailure` leaves the stale record for the next fixer turn (code-correctness, LOW). Removing a file in the run's own verify directory fails only on an I/O fault, which is already logged. Guarding that case would need state the entry does not ask for.
- The test lens asked to move the `PushRequestFailureIsStuck` and `OriginReadFailureIsStuck` rows into `TestLand_FailingStepsAreStuckWithOneNotice` (code-tests, LOW). They are rows of the one broad test of the push wait, and they assert the wait's own Stuck reasons and call sequence. The failing-steps test pins one notice per episode, a different behaviour, so moving the rows saves no test.
- Considered (handler): the change description's `two-way` door, since Land now asks the pusher to push. The push is the landing pusher's own owed push of commits already landed, and Land only moves it earlier. A revert restores the old timing and leaves nothing outward that the old code would not have pushed. No finding.
- Considered (handler): the new Stuck reasons for a failed origin read and a failed push request carry no `way forward:` clause. `PATTERN-refusal-way-forward` binds only `internal/webster*`, `internal/shed*` and `internal/loom*`, and `internal/battenshed` is none of these. The row's other failure reasons also name none. No finding.

All focus entries were driven. The push wait's bound, the failure paths and the held reading with git or pushes off are correct. The retry runs once, only when origin lacks the tip, and other deploy failures surface unchanged. The wiring traces to the entry. Removal of the earlier record is safe when none exists. No halt path still reads the record on disk. The trailers name the defects their diffs remove, and no tested check was loosened.
