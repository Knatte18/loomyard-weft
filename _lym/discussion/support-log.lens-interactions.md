```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's decisions that touch the same state, files, command or invariant, then checked the acceptance criteria and constraints against the decisions they touch.

**Pairs checked**
- D1 / D2 (A changes registrations in files B–F later own): held, because A comes first in `depends_on`.
- D1 / D3: held for the files. Broken for coverage, see finding 4.
- D1 / D4 (B and C may both add rows in `internal/landingshed`): broken, see finding 4.
- D1 / D9 (`export_test.go` is A's and G's alone, but D9 changes how tests enter): broken, see finding 3.
- D2 / D7 (driver hub shapes and the tier2 tests "unchanged"): held. D2 keeps the driver hubs of `smoke_helpers_test.go` as a shape.
- D2 / D10 (A raises no baseline while it merges templates into larger shared shapes): held only if A's net count falls. See finding 5.
- D3 / D7 (the finalize and settled guard refusals and their callers): held for files. The callers are `arbiter.go`, `arbiterconsume.go`, `arm.go` and `drivewiring.go`, which no task owns, so B can change them alone.
- D4 / D5 (`landingparentpush.go` and `landingdeps.go`): held, the files are disjoint.
- D5 / D7 (`aheadwiring.go` is D's, its flow `TestAwait_AheadAwait…` is F's): held for files. A parallel cut on both sides can drop the last test of an ahead-wiring path, see finding 6.
- D5 / D9 ("one step per seam kind, entered as D9 says"): broken, see finding 1.
- D7 / D9 (`TestPusher_SeamsOverAHubWithOnePair` is kept): broken, see finding 1.
- D5 / D8, D6 / D8: held. Neither moves a read.
- D6 / D5 (`subjects.go` is E's, history and reads are separate tests): held.
- D10 / the family bars / D1 (G owns no family files): broken, see finding 2.
- D10 tier2 arithmetic: held. 10,000 + 2,643 = 12,643 ≤ 12,700, and 10,000 + 2,681 = 12,681 ≤ 12,750.
- D11 / D9 (the PATTERN line names only core rows, D9 also deletes tests of `landingshed` and `runpusher` rules): minor mismatch, see finding 7.
- The D5 and D6 acceptance criteria (shorter `wiring.go` and `decision.go`, ratchet lowered) against Open risk 2: held. The record names the overlap with run-machinery-core.
- The D7 acceptance criterion against D7: `TestLoomResumeReconciles…` moves to F but is measured in the "other" group, which has no bar. See finding 8.

**Findings**

1. **MEDIUM — D5, D7 against D9: kept seam steps contradict "enter only through exported verbs".**
   - D5 keeps "one step per seam kind that reads a real path, entered as D9 says".
   - D9 says a seam reachable only unexported is covered by the verb flow, or goes.
   - The wiring, reads and pusher families test seam closures directly: `TestPusher_SeamsOverAHubWithOnePair`, `TestWiring_SeamsReadConfigAndRecords…`, and the export_test seam helpers.
   - D7 keeps `TestPusher_SeamsOverAHubWithOnePair` by name.
   - So either the kept steps break D9, or "one step per seam kind" means one verb flow per seam kind. That is far costlier and does not fit the D5 bars of 1,100 and 900.
   - Fix: state which way it goes. Either seam constructors may stay as the test entry, or the seam steps fold into verb flows and the bars are recomputed.

2. **MEDIUM — D10 against D1 and the family bars: no task owns the gap between the summed bars and the package target.**
   - The bars sum to 2,600 + 1,600 + 1,200 + 1,100 + 900 + 700 + 500 + 1,000 + 723 + 208 + 1,137 = 11,668.
   - D10 needs at most 10,000. That relies on at least 1,668 of template overlap, inferred from today's 1,933.
   - If every bar is met and the package still lands above 10,000, G can't reach D10. G owns no family test file, and Open risk 3 forbids raising a bar.
   - The record names no task that cuts further, so the run would stall at G.
   - Fix: let G cut any family's steps, or set D10's tier1 target to what the bars guarantee and let the ratchet take any surplus.

3. **MEDIUM — D1 against D9: `export_test.go` is frozen to A and G, but D9 removes test-only exports as an entry.**
   - `export_test.go` exports `DriftDepsAt`, `DriftDepsWithDecisionRecord` and others, which `driftwiring_test.go` uses.
   - Under D9 these are test-only entries, not functions loomcli "exports for `cmd/lym` or a shed".
   - A family task that cuts a test using them can't remove the export, because D1 gives the file to A and G alone. No task is told to drop exports.
   - Fix: give G the job of removing the exports the families left unused, or name the owner of each export.

4. **MEDIUM — D3 against D4: B and C can both add rows in `internal/landingshed` in parallel.**
   - D3 has B add `landingshed` tier0 rows for rules only a deleted queue step asserted.
   - D4 deletes local landing steps "that assert a `internal/landingshed` rule", with no row-first clause. Any row it does add would land in the same `landingshed` test files B edits.
   - That breaks D1's no-shared-file promise, or C silently drops coverage.
   - Fix: give C the same "row first" clause and name C's `landingshed` test file, or route all `landingshed` rows through B.

5. **LOW — D2 against D10: A can rise for a family even when the package falls.**
   - D10 says A states no raise. A larger shared template can raise a family's count while the package total falls.
   - The ratchet judges the package, so this holds as long as A's package total falls.
   - The D2 acceptance criterion asks for before and after figures but sets no bar for A.
   - Fix: add "A's tier1 package count does not rise" to the D2 acceptance criterion.

6. **LOW — D5 against D7: parallel cuts on both sides of the ahead-wiring path.**
   - D moves `aheadwiring.go` rules into the core and keeps one step per seam.
   - F cuts `TestAwait_AheadAwait…`, which is that wiring's flow.
   - Neither task is told the other's flow is the last coverage of the merge in the ahead await.
   - Fix: name which task keeps the real-merge ahead-await step.

7. **LOW — D11 against D9: the PATTERN text is narrower than D9's deletion rule.**
   - The entry text says "never by a test of a core row's rule".
   - D9 also deletes tests of `landingshed` and `runpusher` rows. The background covers this, but the one-line entry does not.

8. **LOW — D7 against its acceptance criterion: `TestLoomResumeReconciles…` moves to F with no bar.**
   - It is in F's scope but measured in the "other" group (1,137), which has no bar.
   - So F's change can leave it at any cost while the summed bars still count it at 1,137.

Tool call: one grep, for the callers of the finalize and settled guards and for the users of the `export_test.go` helpers. My context did not have either.
