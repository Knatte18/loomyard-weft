```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix change set, covering whether each set-shaped finding's members are all handled.

**Findings left unchecked:**
- F8: batten's use of the shared driver was already confirmed by the fixer.
- F9, F11 and F12: their premises are single sites, not sets.
- F10: only partly checked. I did not verify that anything pins a restart keeping a recorded `budget-escalation` class. The `ClassBudgetEscalation` hits in `stopidentity_test.go:347-353` were not read, and F10 did not name it.

**Findings:**

1. **MEDIUM** (F1): `contracts/stencils/bouncer/bouncer-fragment-decision.md`, last line, with the new `- none:` verb line in `bouncerdecision.go` `decideVerbs`.
   - A marked decision-cause brief now says "report back to your parent session without resuming". The template then says unconditionally "Then resume the run with `lym loom resume`."
   - The line above also reads "then record the segment's outcome with exactly one of:" (`answerRoute`), followed by "- none".
   - The new test asserts only the `- none:` text, so it passes with the contradiction in place.

2. **MEDIUM** (F1): the cause detail of a marked round (`blockingEscalationDetail` in `bouncer.go`, and `holdAcceptOverOpenEntries` in `bouncerdecision.go`).
   - Both still say "which no automatic accept passes: accept them, or continue for another round".
   - `escalateRecording` appends the operator sentence after it, so the marked brief still offers an accept and a continue that the orch cannot run.
   - This is the same set as F1, which is texts offering a refused verb. The existing `AutoAccept` awaits row produces exactly this brief.

3. **LOW** (F1): the `BouncerConfig.HardCap` doc in `bouncer.go`.
   - It still says "every escalation there offers only accept".
   - A round marked as the operator's now offers no accept in its brief, verbs, notice or Reason.

4. **LOW** (F1): `contracts/stencils/stencils.go`, the `BouncerFragmentDecideCapped` doc.
   - It still says it "applies to a round at or past its perch's hard cap".
   - A marked round there now takes `BouncerFragmentDecideOperator` instead.

5. **LOW** (F6/F7 set): two texts say the closed scope takes no new record entry, with no exception for a `bug` entry's two titles:
   - `contracts/stencils/loom/loom-rubric-code-review.md:123`: "The record takes no new entry once this review has begun".
   - `contracts/stencils/darn/darn-template-write.md:53`: "the record takes no new entry".
   - I read only the grep lines, so surrounding text may qualify them.

F2, F4 and F5 are covered. The new reads in `awaitsOperator` match every unreadable input that `ReadEscalationFacts` gathers. F3's branches each have a row.

**Tool calls:**
1. Grep for texts offering accept: my context held only the shedadapters and some stencil sites.
2. Grep for texts naming the cap or autonomy way forward: the repo-wide set was not in context.
3. Grep for "scope closed, no decision" texts: only the earlier narrower greps were in context.
4. Grep for readers of the mark, unreadable inputs and fragment listings: needed the full set for F3, F4 and F1.
5. Grep of the `shedadapters` `doc.go` and the budget-class tests, plus a few `bouncer.go` lines: `doc.go`'s hard-cap lines and the test coverage were not fully in context.

I created no throwaway repositories and changed no files.
