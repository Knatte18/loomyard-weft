```yaml
lens: interactions
outcome: reported
```

Lens: interactions between the record's own decisions. I made no extra tool calls.

**Findings**

1. MEDIUM — D2 against D5 (`burlerengine`): the outcome-mapping wording overlaps.
   - D2 moves "the mapping from a shuttle outcome and the gate's answer to a review or fix result" into a burlerengine pure function with a table.
   - D5 deletes, as a lower package's re-check, "the shuttle's outcome mapping in `burlerengine`".
   - Both name an "outcome mapping" in the same package. A plan writer could delete the tests whose cases D2's table needs as rows, or could keep shuttle-owned assertions as rows of D2's table.
   - Fix: say D5 deletes only assertions on how `shuttleengine` classifies its own outcome, and that burler's mapping over that outcome is D2's table.

2. MEDIUM — D4 against D5 (`loomrecipe`): the kept shed flows assert what D5 deletes.
   - D4 keeps three flows through the real shed: sequence, resume, and escalation with review budget.
   - The tests these flows replace (`TestBounceRouting_*`, `TestResume_*`, `TestReviewBudget_AppliedByNewAndRouting`) assert routing outcomes.
   - D5 deletes "`shedengine`'s routing in the `loomrecipe` flows" as a lower package's answer.
   - Neither decision says what the flows still assert. Read together, they can leave each flow with no assertion of its own, or gut the budget and escalation rules that `loomrecipe` configures.
   - Fix: say the flows assert the route the loomrecipe rows and settings produce, such as budget exhaustion blocking or a stuck run going on at the declared target, and that D5 removes only assertions on generic shed routing that does not depend on loomrecipe's rows.

3. LOW — D5's deletion of `testdata/glyphchain` subdirectories against D4's planglyph flow and the tier0 glyphchain tables.
   - The subdirectories (`callers`, `callees`, `dirname`, `shapes`, `other`) each back one leg, such as caller coverage or a func named like an interface method.
   - D4 folds five tier1 glyphchain tests into one flow but does not say that flow keeps the caller-coverage and redundant-package legs.
   - If the flow drops a leg, D5 then deletes its fixture and the rule goes untested. Only D1's general "every gate passes" criterion stands against that, and it cannot catch an untested rule.
   - Fix: D4 lists the legs the planglyph flow keeps (Delta, unreferenced handle, rework generations, redundant package, typed caller coverage), or makes them rows of the tier0 glyphchain table.

4. LOW — Acceptance criteria D4 for planglyph against D6 and the `git-reads-in-process` open risk.
   - The criterion wants planglyph's tier1 git calls below the before figure.
   - If `git-reads-in-process` lands mid-run, the drop may come from that landing rather than the cut, and the criterion still passes.
   - D6 only names the landing; the criterion does not ask that the cut's own share be shown.
   - This is acceptable, but the criterion does not prove the eight-to-two fold cut git calls. The two-test count criterion carries that instead.

**Pairs checked**

- D2 (loomcore move) × D5 (delete loomcli tests of loomcore rules): held.
- D2 × Constraint `PATTERN-loom-core` and `PATTERN-leaf-packages` (words kept, stdlib only): held.
- D2 (planglyph git failure mapping) × D4 (hostile-git test, one exec per shape): held; the wording matches.
- D2 (planglyph row) × D7 (tier0 spawns nothing): held.
- D2 (burlerengine mapping) × D5 (delete shuttle mapping re-check): broken, finding 1.
- D2 (new production file) × Constraint `PATTERN-file-length` and the ratchet entries: held.
- D2 × Constraint `PATTERN-test-only-code` (moved function has a production caller): held.
- D3 (fold `fakeShuttle` and `shedfake`, no new stand-in) × Constraint `PATTERN-test-stand-ins`: held.
- D3 (planglyph rig on glyphchain) × D4 (hostile-git test with planted config and a PATH stand-in): held. The hostile test needs its own repo, but D3 does not forbid that.
- D3 (helpers fold) × D5 (delete helpers nothing reads): held.
- D4 (loomcli single-case flows fold, cap lowered) × D2 (flow rules move to loomcore): held. The cap is set after both.
- D4 (loomcli cap) × the D4 acceptance criterion (cap equals the remaining sites): held.
- D4 (loomrecipe shed flows) × D5 (delete shedengine routing assertions): broken, finding 2.
- D4 (planglyph eight to two) × D5 (delete glyphchain subdirectories): weak, finding 3.
- D4 (planparser Validate table) × D5 (keep `TestValidate_GoldenFixture_ZeroFindings`): held.
- D4 (burlerengine prompt table of Go-filled values) × D5 (delete static wording pins): held.
- D4 (burlerengine tier1 and tier3 kept) × D7 (tier rules): held.
- D5 (keep enforcement guards; self-tests may fold) × D4: held.
- D5 (refusal way forward stays asserted) × D2 (loomcore words kept): held.
- D5 × D8 (removed names updated; dated reports stay): held.
- D6 (before costs measured ahead of the first change) × Notes (rig card first): held. The measurement call has to come before the rig card, and the notes say so.
- D6 × the D4 git-call criteria and the `git-reads-in-process` risk: weak, finding 4.
- D7 (`t.Parallel` unless global state) × loomcli seam-setting tests: held. The exception covers them.
- D8 (inventory rows updated, preamble kept) × `PATTERN-research-preamble`: held. A rename does not act on a verdict.
- The D1 criterion (each package has fewer lines) × D2 and D3 (new tables and rigs): held. loomcore sits outside the criterion.

No further tool calls.
