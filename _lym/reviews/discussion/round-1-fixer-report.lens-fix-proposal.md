```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the review proposals the fixer carried out as proposed.

Proposals challenged: F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12, F13, F15, F16, F17, F18, F20, F22, F23, F24, F25, F26.
I found no case against F4, F8, F9, F11–F13, F15–F17 or F20–F26, apart from those below.

1. **BLOCKING**: the snapshot wait bound can never fire.
   - Changed text: D2's entry bullet, "On entry it removes the plan-ahead record a former Ahead-Check wrote, whole, and clears B's plan-ahead mark" (F3). Against it, D2's yield bullet, "records the time of its first such yield in the plan-ahead record" and "Once `tapestry.plan_ahead.snapshot_wait_min` has passed since that first yield" (F6).
   - Summary: F3's removal on entry and F6's timer, stored in the same record, cancel each other out.
   - Evidence:
     - D2 says "A yield ends the pass with `ExitYield` … and the dobby's next pass re-calls the row".
     - Each re-call is a new entry into Ahead-Check, so it removes the record whole, including the first-yield time. The timer restarts on every pass and the bound never fires, which is F6's premise left unresolved.
     - The same re-entry clears and then sets `ahead_of` again on every pass. Through D9's own setter, that is one board commit and push per pass while B yields.
   - The removal needs to happen only on an entry that is not a re-call after a yield, for example only when the record holds a verdict. Or the first-yield time needs to survive the removal.

2. **MEDIUM**: D7's coverage check is undefined for gate findings that name no card.
   - Changed text: D7's "A report its parser refuses, or one in which some gate finding's card is named by no entry, is a fixer failure" (F10).
   - Summary: some plan gate findings carry no card, so the check cannot be applied to them.
   - Evidence: `internal/planparser/validate.go:26-36`. `ValidationError.Card` may be empty and then prints as "check: detail", for example `index-file-mismatch` at `validate.go:270`.
   - Depending on how Go reads an empty card, such a finding either always fails the check (the fixer cannot name an empty card) or is never checked. The D7 criterion covers neither case.

3. **MEDIUM**: a park mark that was written but not yet committed defeats the crash ordering.
   - Changed text: D6's "Only after it reads the committed park mark through `runfsm.Judge`, the dobby ends the run's processes" and "commits it, when the mark is absent" (F7). Against it, "`pairteardown.ReadRun` reads the park mark from the pair's records when the pair stands on this machine" (F11).
   - Summary: Judge cannot tell a committed mark from one that is only on disk, so a crash between the write and the commit produces the wrong state.
   - Evidence: with the pair local, ReadRun reads the plan-ahead record from the pair's working records, the same way `childHere` does at `internal/pairteardown/runread.go:229-237`.
     - The dobby then reads Parked and closes the session.
     - The next call finds the mark present and, under "when the mark is absent", writes and commits nothing.
     - The mark is never pushed, so other machines read Running through F11's origin read.
   - The guard needs to be "absent or not committed", or ReadRun needs to read the committed tip.

4. **MEDIUM**: D6 states a bound the design does not hold.
   - Changed text: D6's Bound, "The dobby makes no plan-ahead start (D1) while the runs it holds parked number `beam.max_runs` or more … So parked runs … never outnumber the run places" (F25).
   - Summary: the start gate counts parked runs only at start time, so the stated cap does not hold.
   - Evidence: with `beam.max_runs` N and N−1 runs parked, the dobby may start more plan-ahead runs. Each of them, holding a slot while it plans, parks later at Ahead-Await or Dependency-Await. Parked runs can then reach about 2N−1.
   - The cap needs to count runs that are planning ahead as well as parked ones, or the sentence needs to state the looser bound.

5. **LOW**: the default for `check_model` may be a list, which the record never says a single session handles.
   - Changed text: D2 and Constraints, "`check_model` defaults to the value of `tapestry.plan.reviewer_model`" (F18).
   - Summary: `tapestry.plan.reviewer_model` can be a list, so its value may not be a single model-spec.
   - Evidence: a config test sets `plan.reviewer_model=["opus[medium]", "sonnet[high]"]` and expects it stored as a list. It is the `setFlags` row at line 1583 of the config test found by grep.
   - The record never says whether the one check session takes the first entry or whether the fallback refuses a list.

6. **LOW**: resuming after the over-cap Stuck can silently drop the fixer's proposals.
   - Changed text: D7's over-cap way forward, "record the calls with `lym loom decision add --amends-plan`, then `lym loom resume` … The resume re-runs only D5's step 5 gate and step 8" (F5).
   - Summary: the Stuck's text does not warn the parent that resuming without recording the calls discards them.
   - Evidence: if the gate was clean and the parent resumes without recording anything, step 8's clean branch marks the record settled and is Done. All of the fixer's over-cap proposals are dropped without notice.

Further tool calls:
- grep for a plan gate finding struct in `internal/plangate`, `internal/planparser` and `internal/loomengine` (no output): checking whether a gate finding always carries a card, for item 2. My context did not hold the gate finding's type.
- grep for `path-missing` in `internal`: finding which package holds the plan gate's findings, for item 2. The first grep found nothing.
- read `ValidationError` and the `index-file-mismatch` site in `internal/planparser/validate.go`: confirming that the card can be empty, for item 2. My context did not hold that file.
