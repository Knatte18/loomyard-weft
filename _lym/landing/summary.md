# Dependency-Await re-aligns a plan written ahead onto landed dependencies

A run that planned ahead of unlanded dependencies merged the parent at `Dependency-Await` once they landed,
then went straight on to `Drift-Await` with a plan still written against the dependencies' snapshots
and a drift baseline captured before the merge.
After the merge the row now re-aligns the plan:

1. It takes the drift baseline capture again on the merged tree (`driftengine.Recapture`).
   A scope of off or deferred skips it.
   It waits on a capture that holds the capture lock, and starts none when a passed capture on the merged tip exists.
   Otherwise it starts the capture as `Drift-Baseline` does, detached or in this process, and waits for it to end.
   `CheckMainCapture` admits a main capture at a running `Dependency-Await` and at its capture halt,
   and `lym drift defer` is admitted at that halt too.
2. It runs the plan gate over the merged tree with the snapshot exemption set aside (`loomshed.PlanGateFindings`).
3. It runs the new `ahead-align` fixer mode (`landingshed.RunAheadAlign`): one cold session that changes no file.
   The session writes a re-align report of proposed decision entries, each naming the cards it changes and the gate findings it covers.
   Go parses the report (`ParseRealignReport`, which refuses no unknown key) and checks that every finding is covered.
   It then counts the cards against the new `tapestry.plan_ahead.realign_cap` (default 8; below 1 is refused naming the key).
   At or under the cap, each entry is recorded with `--amends-plan` through the `decision add` verb's own code, under the label `ahead-align`.
   The realigned mark and the entry titles land in the plan-ahead record in the same commit.
   Over the cap, no entry is recorded.
4. It sets the merge record's aligned tip to the merged tip and marks the plan-ahead record merged.
5. It routes:
   - with a plan amendment record, it marks the record settled and returns a `Reroute` Stuck to `Plan-Burler-Review`, keeping `ahead_of`;
   - with a clean gate, it settles, clears `ahead_of` and is Done;
   - with findings and no amending entry, it is Stuck for the parent.

A re-entry skips each step whose mark the record holds.
A settled record with the amendment record still present routes to the plan review again.
Every new Stuck names its way forward: the cap, gate findings with no amendment, a refused re-capture,
a fixer report that never passes Go's check, and a recording the decision verb refuses.

## Design decisions

- **The ahead-align label is in-process only.**
  `decisionInput.aheadAlign` carries the row's entries.
  `decisionVerb` admits `by: ahead-align` only with them, so `--by ahead-align` on the command line is refused.
  The call is made as no strand, as the operator's own shell is.
  `newDecisionDeps` now builds the verb's side effects for both the command and this call.
- **Step 8's Stuck on findings with no amending entry names no goto to Plan-Burler-Review.**
  `settledSegmentGuard` refuses that goto while Plan-Bouncer's settle is live and no newer amendment exists.
  So the ways forward are `lym loom decision add --amends-plan` then `lym loom resume`, or a goto to `Plan-Write`.
- **The recorded decision text names its cards.**
  Go appends `Cards: <slugs>.`, or `Cards: none named; some card of the plan must carry this entry.`, to each entry's decision.
  The plan review then finds the cards in the record itself.
- **Fixer turns.** One session gets three turns, charged in `Dependency-Await`'s own attempt record, never Parent-Align's.
  A call that finds every turn spent starts a fresh session, since the failure's way forward is a resume that runs the fixer again.
- **The re-align seams check their inputs when called.**
  The entry fills them for the after-plan row, and the before-plan row reads none of them.
  So a row that never re-aligns builds without a plan index or drift wiring.
  `realign_cap_setting` is read at call time; a row that names no setting is refused then, with its way forward.
- **Landing commits.** `Fabric.LandingCommitsBetween` names each dependency's landing commits in the merged range for the fixer's prompt.
  The range runs from the merge record's task base to the merged tip.
- **Test tier.** The row, the fixer loop, the parser, the re-capture and the cap tests drive fake seams, so they run at tier 0.
  That is the lowest tier that fits, although the acceptance criteria named tier 1.
  The new fabric read is pinned at tier 1 over a real repository.

## Tests

- `TestDependencyAwait_Call_ReAligns` (`internal/loomshed`): the clean route, entries under the cap with the mark in their commit and a reroute keeping `ahead_of`, re-entries over settled, realigned and merged records.
- `TestDependencyAwait_Call_Stucks`: one table reaching each Stuck and its way forward: the cap, gate findings, a refused re-capture, a failing fixer report, a refused recording.
  It also drives the merge's three refusal kinds at both `Ahead-Await` and `Dependency-Await`.
  The cap row then records a hand amendment and resumes to a reroute with no second fixer.
- `TestRecapture`, `TestCheckMainCapture` and `TestDefer` rows (`internal/driftengine`): the skips, the wait on a held lock, a child or in-process capture, each capture halt, and `lym drift defer` admitted there.
- `TestParseRealignReport`, `TestCheckRealignReport`, `TestAheadAlignTable` and `TestRunAheadAlign` (`internal/landingshed`).
- `TestDecisionVerb_AheadAlignLabel` (`internal/loomcli`): headings read `(ahead-align, <date>)` with each title in the amendment record, and the flag form is refused.
- `TestDependencyAwaitEntry_RealignCap` and `TestRenderLandingCommits` (`internal/shedrecipe`), the `realign_cap` default and zero rows of the tapestry config test, and `TestLandingCommitsBetween_KeysTheRangesLandingsByRun` (`internal/fabricengine`).

## To check

- No test drives the whole re-align over a real hub: the detached re-capture with the local parent behind origin,
  the in-process recording's commit, and the reroute through the Plan-Review ring back into `Dependency-Await`.
- The ahead-align fixer's stencil has not been run against a live session.
- The unreadable-snapshot Stuck belongs to `Ahead-Check` and keeps its existing tests; this change adds no row for it.

## Merge danger

**Door:** two-way
**Blast radius:** loom
