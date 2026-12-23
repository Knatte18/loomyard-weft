---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: open
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/gatecli/ratchet.go:386
    summary: "A count with no source of its own still takes the landing that lowered any other count, so on every baseline recorded before this change a cost finding can name a landing that did not measure the figure."
    fix: "In riseOrigins (internal/gatecli/ratchet.go), delete the line `origin.Source = gateslot.FigureSource{Commit: baseline.CountsLoweredBy}` and keep the `if source := count.source(baseline.CountsSource); source != nil` block after it, so a count with no source of its own keeps the zero FigureSource; sourceText (internal/gateslot/budgetrecord.go) already renders that as ` at a landing the record does not name`. Leave the CPU fallback to CPULoweredBy, which is kept per machine and so names the right landing. Replace the last line of riseOrigins' doc comment, `A baseline that names no measurement gives what it does name: the landing that last lowered the figure.`, with one saying that a CPU time whose measurement the baseline does not name gives the landing that last lowered it on that machine, and a count gives an empty source. In _lym/landing/summary.md replace the sentence at lines 48-49, `Until a landing measures the package again, a finding names the landing that last lowered the figure, if any, or says that the record names none.`, with text saying that until a landing sets or lowers a count, a finding says the record does not name where that count's baseline was measured, and that a CPU time still names the landing that last lowered it on that machine, if any. In internal/gateslot/doc.go lines 285-286, join the broken sentence: end line 285 with a comma instead of the full stop before `and `landed` keeps`. No new test is needed: the existing climbed-baseline case of TestBudgetJudgment has a source for every count and does not reach the fallback."
---

# Code review, round 2

The fixes hold, bar one path of the first round's F3.
Tier0 of `internal/gateslot`, `internal/gatecli`, `internal/loomcli`, `internal/planglyph` and `contracts/stencils` passed on this tree: 4145 passed, 0 failed, 69 skipped.
No other tier was run in this review.

### [MEDIUM] A count without its own source is credited to a landing that lowered another count

**Location:** `internal/gatecli/ratchet.go:386`

**Issue:** `CountsSource` now holds one source per count, which settles F3 for a baseline set after this change.
For a nil source, `riseOrigins` falls back to `baseline.CountsLoweredBy`.
That field names the landing that last lowered any judged count (`internal/gateslot/baseline.go:58`), not the count that rose.

Take a baseline recorded before this change with 30 processes and 40 git calls, and a landing `c4` that lowers only the git calls.
`foldPackage` sets `CountsLoweredBy` to `c4` and `CountsSource.GitCalls` alone, so `CountsSource.Processes` stays nil.
A later rise in processes then prints "the processes baseline was measured in tier0 at landing c4", though `c4` measured more processes than the baseline holds.

This is the state of the hub's record today.
`lym gate report` lists 842 package rows, none with `counts_source` and 53 with `counts_lowered_by`.
It does not pass with the next landing either: a landing that measures the package without lowering the count leaves its source nil.
The change description says the opposite, "Until a landing measures the package again".

The fallback was in the first round's own fix text, so the fixer did as asked.
The task asks the finding to state where the baseline was measured, and a wrong landing there is worse than none.

## Focus questions

- **Slot wait.** A zero cap gives 250 seconds, any other cap is passed on, and a used-up shared budget gives one second.
  `Pool.Acquire` tries for a slot before its first sleep, so a free slot is taken in each case, barring a drain or a waiter of higher priority.
- **Reach.** The validate verbs use the shared wait, `join-parts` its own index with the same shared wait, and the run's plan gates a fresh wait per load.
  Webster's and Weaver's indexes keep one minute. The change description says the same.
- **Total time of one call.** The slot waits of one call share one budget.
  Each part's type load keeps its own three-minute bound, as before the change, and the chair's calls have an hour.
- **Stencils.** Ten minutes covers the default 250-second wait plus a three-minute load.
  The engine block is included only in the two seat templates, which already render engine blocks; the self-check fragment and the rubric use plain words.
  All three plan writers include the block that tells them to read a passing envelope.
- **Baseline record.** Each count's source is right once it is recorded; the finding above is about one that is not.
  Both package docs list the new keys.
- **Finding text.** The unmeasured figures are named, the run's own tier is used, and a CPU time names its machine and the `--host` flag.
  The report's `latest` entry holds the host and start the text tells the reader to check.
