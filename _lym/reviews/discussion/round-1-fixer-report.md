---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Ahead-Check's entry removes the old record only when it holds a verdict, not on every entry. A yield re-call is a fresh entry, so removing the record on every entry would erase F6's first-yield time each pass and re-set ahead_of every pass (fix-way-forward and fix-proposal lenses)."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The guard is 'unless the records checkout's committed HEAD holds the mark', and ReadRun reads the mark from that committed HEAD, not from 'only when absent'. A mark written but not yet committed would otherwise read Parked, close the session and never be committed (fix-proposal lens)."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Each entry lists the gate findings it covers, and Go refuses a report in which some finding is covered by no entry. A check keyed on 'a finding's card is named by no entry' does not work for findings with an empty card (internal/planparser/validate.go ValidationError.Card, e.g. index-file-mismatch). Every entry, a card-less one too, is recorded with the amends-plan flag, as proposed."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "Dependency-Await runs the merge alone, with no landing gate and no parent-align fixer. B's code branch holds no commit of its own, and the merge-in runs git merge --ff --no-commit (internal/gitrepo/merge.go MergeStart), so it fast-forwards and cannot conflict. In place of a merge-conflict Stuck, the record names the Stuck for the one case that breaks that premise, a code-branch commit, together with its way forward. The attempts record keyed on the row's name belongs to the ahead-align fixer."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed-differently
    reason: "The plan-ahead start counts the dobby's runs whose entry carries ahead_of, planning ahead or parked, against beam.max_runs, not parked runs alone. Counting only parked runs at start time lets runs still planning ahead park later and push the parked count to about 2N-1 (fix-proposal lens)."
  - id: F26
    disposition: fixed
---

# Round 1 fixer-report — discussion decision record

All findings were fixed in `_lym/discussion/decision-record.md`, except F21.
F21 is `decision` class, belongs to the parent, and is left out of this report.
The Open risks line it concerns is unchanged.
`_lym/discussion/support-log.md` is unchanged.

## Changes

- F1:
  - D5 step 4 says `CheckMainCapture` admits a main capture at a running Dependency-Await row.
  - Once the plan-ahead record holds a merged tip, the capture's branch point is that merged tip instead of `pairMergeBase`, since the merge takes the parent's upstream tip and moves no local parent ref.
  - D3's Bound rests Drift-Baseline on the same rule.
  - Two Constraint facts were added: `checkmain.go`'s precondition, and the fact that the merge-in fast-forwards (`--ff --no-commit`) with no local parent ref moved.
  - New D3 and D5 criteria: the capture passes with the local parent behind origin, and Drift-Await finds the capture's head equal to HEAD.
- F2: D6 places `Parked` below Landed, Cancelled, Cancelling and Paused, and above Halted, Landing and Running.
  - Act answers wait, with a new reason `parked` and a refusal that names its way forward.
  - `Aside.Park` is set aside by goto, cancel, discard and the dobby's resume pass, and not by `lym batten run` or `lym loom resume`.
  - Tier0 runfsm criteria were added, plus a Tier1 criterion for a hand run.
- F3 (fixed differently):
  - D6 lists every path that clears the park mark.
  - D2's entry removes a former record that holds a verdict, and D2's Bound has the goto start over.
  - A goto to Ahead-Check after a code commit is refused, naming its way forward.
  - D2 and D6 criteria were added.
- F4: the plan-ahead record carries the marks merged tip, realigned (with titles, committed with D7's entries), merged and settled. A re-entry skips each step whose mark is set, and the capture re-runs only with no passed capture on the merged tip. A D5 criterion was added.
- F5: the over-cap Stuck writes realigned with no entries and marks the record merged with the aligned tip. Its text names both ways forward, and the D7 criterion was extended.
- F6: D2's yield bullet states the `ExitYield` fact and bounds the wait with `tapestry.plan_ahead.snapshot_wait_min` (default 60). The setting was added to the Constraints and a D2 criterion was added.
- F7 (fixed differently): the mark is committed unless the committed HEAD holds it. The dobby closes the run's processes only after reading the committed mark, and the crash orders are stated. Tier2 criteria were added.
- F8: D5 declares `on_reroute: Plan-Burler-Review` and returns Stuck with `Reroute` set. The Bound names the skipped Plan-Write and the per-row reroute cap, so the budget is not shared with Webster's. A Constraint was added.
- F9: the label `ahead-align` sits beside `decisionByArbiter` and is admitted only in process; the heading reads `(ahead-align, <date>)`. The criterion was extended.
- F10 (fixed differently): Go checks finding coverage, and every entry carries the amends-plan flag. The criterion was extended.
- F11: ReadRun reads the mark with no local pair through a new origin read beside `OriginRunStatus`. A `TestReadRun` row was added.
- F12: `ahead_of` joins `replayFields` and has a board setter of its own instead of riding `SetRunStatus`. A replay criterion was added.
- F13: D3 sets the aligned tip, and the criterion asserts it.
- F14 (fixed differently): see the reason in the frontmatter.
- F15: the record is now `_lym/loom/plan-ahead.json`, read and rewritten through `state.ReadJSON` and `state.UpdateJSON`. The Constraint and the round-trip criterion were updated.
- F16: the unreadable-snapshot Stuck was added to D2. The Constraint lists every new Stuck and refusal, and one table-driven Tier1 criterion reaches each.
- F17: added a D2 Review bullet naming `contracts/stencils/loom/loom-template-ahead-check.md`, plus criteria for D6's reopen paths, D9's landing clear and writer survival, and D1's view.
- F18: defaults are `check_model` = `tapestry.plan.reviewer_model`'s value (its first entry for a list), `realign_cap` = 8 and `snapshot_wait_min` = 60, each refused below 1. A defaults criterion was added.
- F19: the term "parked run" is kept. The glossary line tells it apart from a halted run's parked driver, and its Never list says so.
- F20: D5 step 2 and D6's resume key on Pending over B's current `depends_on`; a dependency that is not recorded is met only by landing. A D6 criterion was added.
- F22: D6's resume goes on at D3's merge for Ahead-Await and at D5 step 3 for Dependency-Await.
- F23: D4 limits the snapshot inputs to an unmerged record.
- F24: D1's waiting-list sentence was replaced as proposed.
- F25 (fixed differently): see the reason in the frontmatter.
- F26: the Constraint now cites `starts.go`'s `slotsTaken`, with `OwnedElsewhere` read from the dobby state record.

## Self-check

- fix-consistency, MEDIUM: the fixer-failure goto to Plan-Write kept D4's exemption on. Fixed: a goto from Dependency-Await to Plan-Write after the merge marks the record merged and settled (D6, D7), and a D6 criterion was added.
- fix-consistency, LOW: D5 step 5's "not yet marked merged" was false on a resume. Fixed: step 5 now states why the exemption is off on both runs.
- fix-consistency, LOW: D9 did not list Ahead-Check's entry clear. Fixed.
- fix-consistency, LOW: D3's Done keyed on merged, not settled. Fixed: it now keys on settled.
- fix-claims, MEDIUM: "HEAD is then the merge base" does not hold when the local parent lags origin. Fixed: the capture's branch point is the merged tip (D5 step 4, D3 Bound, Constraints), and criteria were added.
- fix-claims, LOW: same as the second fix-consistency LOW finding (duplicate). Fixed.
- fix-proposal, BLOCKING: the entry removal reset the snapshot-wait timer. Fixed: removal happens only when the record holds a verdict, and ahead_of is written with the verdict. The D2 criterion was extended.
- fix-proposal, MEDIUM: gate findings may carry no card. Fixed: coverage is checked per finding (D7), and the criterion was extended.
- fix-proposal, MEDIUM: a mark that was written but not committed defeats the crash order. Fixed: the guard and ReadRun read the committed HEAD, and a Tier2 criterion was added.
- fix-proposal, MEDIUM: the parked-run bound did not hold. Fixed: the start counts ahead_of runs.
- fix-proposal, LOW: the `check_model` default may be a list. Fixed: it takes the list's first entry.
- fix-proposal, LOW: a resume after the over-cap Stuck drops proposals silently. Fixed: the Stuck's text names the report path and warns. A criterion was added.
- fix-way-forward, BLOCKING: same as the fix-proposal BLOCKING finding (duplicate). Fixed.
- fix-way-forward, MEDIUM: same as the fix-consistency MEDIUM finding (duplicate). Fixed.
- fix-way-forward, MEDIUM: a crash after the settled mark and before the reroute skips the ring. Fixed: step 1 is Done only with no plan amendment record, and a settled record with one present routes again. A D5 criterion was added.
- fix-way-forward, LOW: "returns Reroute" named the wrong mechanism. Fixed: it now reads Stuck with `Reroute` set (`internal/shedengine/producer.go`), in D5 and its criterion.

## Gate repair

- `citation-path-missing` on the check session's stencil, at D2 and at the D2 Review criterion: the task creates the file, so both citations now carry ` (new)` after the closing backtick.

## Disputed

None.

## Deferred

None.

## Rulings

None.
