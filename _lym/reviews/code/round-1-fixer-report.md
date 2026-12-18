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

# Fixer report, round 1

## Changes

Three commits, one per group of findings that share files, then one for the self-check's findings.

- F1: `gateslot.BudgetFindingLines` reads each `gate test: budget finding: ` line of the log, once each, cut of its prefix and its way forward.
  `verifyFailureFindings`' budget-only arm joins them with `; ` between the stop clause and the way forward, so the halt's first paragraph carries the measured and allowed counts.
  `verifytree.BudgetStopLead` names the stop clause's opening in one place.
  The `loomshed` row builds its log from literal finding lines, one repeated indented as a failure report does.
  The shedadapters halt test's budget stop is now a literal in the shape production gives.
  A time finding's line carries its measured seconds and budget, so it needs no other clause.
- F2: `BurlerHalfDeps.GotoVerb` and `ResumeVerb` feed `wayForward()` and the halt's resume clause.
  `shedrecipe.Env.GotoVerb` is new; `Env.Resume` already named each driver's resume command, so the entry passes both on.
  Batten sets `lym shed goto <slug>` and `lym batten run <slug>`.
  Loom leaves `GotoVerb` empty, which names its own verbs, since `internal/loomcli/wiring.go` sits at its file-length ratchet.
  A row of the no-accepted-review refusal test builds the producer with the batten verbs and asserts the clause.
- F3: a terminal stop that is not a budget stop archives the fixer report alone, so a resume runs the fixer again, and the reason says so.
  A budget stop keeps the round, and the reason says a resume hands the fix to judgment.
  The budget stop is told from the stop paragraph by `verifytree.BudgetStopLead`.
- F4: `terminalGateStop` keeps the `Full log:` path as `; full log: <path>` after the first paragraph.
- F5: `checkGates` returns a terminal entry's findings apart.
  `Fix` then writes a new skipped fixer report, spawns nothing and returns `Skipped` with a failed `Gate` holding the stop, so `fixedExit` halts at once.
  A row of `TestEngine_Fix_Outcomes` covers it.
- F6: a budget stop keeps the round only when the fixer report passes the fixer-report check (it parses and lists each finding's disposition, the engine's `spawned` key not held against it).
  Otherwise the report is archived alone.
  Rows of the terminal-gate test cover a budget stop over an unparsable report and an unjudged stop.
- F7: `fixedExit` skips its `cancelErr` check on a terminal stop and returns the Halt.
  The review's unverified point is settled: `internal/shedengine/run.go:381` takes the paused arm only when the producer returned an error, and a Halt with a nil error persists as blocked at `run.go:416-434`.
  No test row, since no corner of it broke before and it loses no data.
- F8: the three recipes' `Code-Burler-Fix` verify-gate comments say a failure no fix mends halts the run at the row and a resume continues from the kept review.
- The change description at `_lym/landing/summary.md` names the halt's contents, the two resume effects, the no-work halt and the driver's verbs; `lym loom validate-description` passes.

Red-checks, each run with `lym gate test --tier 0` and a `-run` filter, the code broken first and restored after:

- `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`: with the non-budget and unparsable-report condition forced false, the unjudged and unparsable rows failed on the missing archive; with the log-path return cut, every halt row failed on the reason; with the `spawned` key left in the check, the keep row failed.
- `TestBurlerFixProducer_Call_RefusesARoundWithNoAcceptedReview`: with `wayForward()` naming the loom verbs, the batten row failed.
- `TestEngine_Fix_Outcomes`: with the terminal branch of `checkGates` off, the new terminal row failed on outcome, skip and gate.
- `TestVerifyFailureFindings`: with the counts clause off, and again with the dedupe off, the new row failed.

The final `lym gate test --guards` call over `gateslot`, `shedadapters` and `loomshed` passed, as did the earlier one over those and `verifytree`, `burlerengine`, `shedrecipe`, `loomcli` and `battencli`.
`lym loom lint-comments` reports no finding.
No commit loosens a check.

## Self-check

- fix-code-correctness, LOW, fixer-report check weaker than the gate entry's: fixed, the check now parses the review and the report and checks the dispositions.
- fix-code-correctness, LOW, budget stop detected in the whole reason: fixed, it is read from the stop paragraph.
- fix-code-consistency, LOW, type doc lags: fixed.
- fix-code-consistency, LOW, `motif-recipe.yaml` row has no sentence: disputed in the report, not in the frontmatter, as a premise the code does not hold: the row's `discussion` gate has no verify stop, and the fork named no terminal result there.
- fix-code-consistency, LOW, sibling way-forwards still name loom verbs: the change description keeps them as follow-up; they are outside F2's named site.
- fix-proposal, LOW, repeated finding lines: fixed by deduping, and a row repeats a line indented.
  The `; ` join is the review's own, and the line text is unchanged.
- fix-proposal, LOW, fixer-report check weaker: the same as the correctness lens's, fixed once.
- fix-proposal, LOW, "in the task worktree" dropped: fixed, the hint stays when the verbs are the loom defaults.
- fix-proposal, LOW, F7 caveat unchecked and untested: the caveat is read and settled above; no row, as F7 says.
- fix-proposal, LOW, budget stop in the whole reason: the same as the correctness lens's, fixed once.

No fork returned without a report.

## Disputed

(none)

## Deferred

(none)

## Handed to the parent

(none)

## Rulings

(none)
