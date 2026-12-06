```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, find what else reads, asserts or describes it, and report any of those the diff leaves wrong.

**Per change, the affected set and whether the diff covers it**

1. **`drivenNoFurther` in the pass driver's run filter, which changes `d.runs` and `recordOwed`.**
   - Readers of `d.runs`: runnotice.go:201, knockoff.go:275, parked.go:65 and :131, waitreminder.go:89, and starts.go:318/456/556/592. Each one already skipped a run that is not `running` or not parked, or relies on the slot rules. None of them needs a cancelled run, so all are covered.
   - The leftover teardown (leftover.go:145), the kept-pair notice (leftover.go:226), `clearDoneRuns` (donerun.go:42), catchupwait, gatehold and runwatch all read `d.listedRuns`, which is still the full listing. Covered.
   - `recordOwed` and `recordPauseEpisodes` now drop a cancelled run's state entry, the same way they already drop a done run's. `leftoverKind` reads `rs.OwnedElsewhere`, but `run.OwnedElsewhere` from the RunView still guards the same case. Covered.
   - The `drivePasses` doc comment is updated. Covered.
2. **Heartbeat filter (passes.go:452).** The heartbeat doc mentions no state filter. Covered.
3. **`runGoing` and `countsAhead` (starts.go).**
   - Doc comments are updated, and doc.go:115 is updated.
   - The fast-lane wording in docs/overview.md:947 says "no run going" without naming states, so it stays true.
   - A restart under the same slug is still blocked by the released-task `StartRefusal` (dobbyreads.go:737). Covered.
4. **`BuildView` (Kept collected from the full listing, Runs and slotRuns now drop cancelled runs).**
   - The `View.Runs` field doc, the `BuildView` doc and doc.go:743 are updated.
   - The consumer `DobbyLines` (overviewdobby.go:52–103) draws Runs and Kept separately, so it is unaffected. Covered.
   - cancel_integration_test.go:206 asserts the overview drops the slug only after `--remove`, so the change does not contradict it.
   - dobbyruns_integration_test.go reads RunViews, not `View.Runs`, for cancelled runs. Covered.
   - The comment at view.go:163–164 still talks only about a done run with a held driver lock. With the new cancelled clause beside it, it is still accurate. Covered.
5. **`HubSlots` skips a cancelled run (dobbyreads.go:172).** The doc comment at :132 is updated. doc.go's slot rule says other dobbies' runs "count by the same rule", and with this change they do. Covered.
6. **doc.go:80–81 done/cancelled rule.** It matches docs/overview.md:1924–1925, which says a cancel keeps the record in state `cancelled`. Covered.
7. **Repository rules, PATTERN entries and commit trailers.**
   - This round declares no PATTERN changes.
   - The change touches no stencil.
   - The commit's `Root-Cause:` trailer is present, and there are no `Pattern-Departure:` or `Loosened-Check:` trailers.
   - `runStateCancelled` follows the existing `runStateDone` precedent for a local state literal. Covered.

**Findings:** none. Every reader, test, doc and rule the changes touch is either updated in the diff or unaffected by it.

**Tool calls**
1. grep of doc.go, docs, specs and stencils for done-run and slot wording: the doc.go slot rule and the docs/ hits were not in my context.
2. Read of the doc.go heartbeat and slot-rule sections, the overview.md hits and the `View` consumers: the beamcli and overviewdobby consumers were not in my context.
3. Read of overview.md's cancel lines, overviewdobby.go's use of Runs and Kept, and the cancel and dobbyruns tests that assert `View.Runs`: these consumers and tests were not in my context.
4. Read of cancel_integration_test.go:140–200 and overviewdobby.go:45–110: to check whether any assertion expects a kept-pair cancelled run in `View.Runs`.
5. grep for `overviewListsSlug` uses and "cancelled run" wording in docs: to find the remaining assertions and docs.
6. Read of the heartbeat body and the `RunView.State` doc: to check whether either describes the done-only filter.

I created no throwaway repositories.
