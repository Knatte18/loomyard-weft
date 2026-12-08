```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens found 3 findings, all in docs and the orch role text: the diff leaves them describing the old behaviour.

**Per change, the set found, covered or not:**

1. **Parent's circling call passes over a live arbiter hold.** Changed: `settlerRefusal`, `circlingVerb`, the removed `circlingWayArbiterHolds`, the new `circlingWayArbiterUnended`.
   - `internal/loomcli/circling.go` file doc, the verb doc, the long help, and `internal/loomcli/doc.go`: covered.
   - `circling_test.go` Records and Refusals rows: covered.
   - `contracts/orchrole/role-run-calls.md:56-57`: **not covered** (F1).
   - `contracts/orchrole/role-chases.md:11`: **not covered** (F1).
   - `internal/shedarbiter/doc.go:19`, "a verb that admits one settler per stop": **not covered** (F3).
   - `docs/overview.md`: has no settler-rule text, so nothing to change. Line 955, dobby's "a stop told only once the run's arbiter no longer holds it", still holds.
   - `docs/research/stop-classes-remeasure.md:75` is a measurement report, so it is exempt.
2. **New hand-on cause `overridden`.** Added in `sheddriver.CauseOverridden`, written by `shedarbiter` `conclude`, `handOnWith` and `settleFresh`.
   - Driver `arbitrate.go`: it treats every non-resume as a hand-back. Covered.
   - `drivehandback.go` render prints any cause. Covered.
   - `tacklerconsume.go` is tackler-only. Not affected.
   - `HandBackQuestionCause` is not reached on the overridden path. Not affected.
   - `contracts/orchrole/role-run-calls.md:102-105`, the orch's classification of a hand-on by its cause: **not covered** (F2).
   - `internal/shedarbiter/doc.go` gets a new section, but its line 26 still says a call ends as a hand-on naming a cause "in three cases". That one is minor and folds into F3.
3. **`overridden` mark in the attempt directory.** Added `MarkArbiterOverridden` and `ArbiterOverridden`, and folded `arbiterMarkPresent` into `ArbiterApplied`. The `loomengine/arbiter.go` file header was updated. Covered; the only readers are `shedarbiter` and `loomcli`.
4. **Envelope key `arbiter_attempt_ended` and the hub-event text suffix.** Nothing reads either beyond the test, which covers it.
5. **`pairShuttleRunner`, extracted from `stepStopRunner`.** Both callers are in `loomcli`. Covered.
6. **Repository rules.**
   - PATTERN-refusal-way-forward: the new refusal ends with a `way forward:` clause and a broad-test row reaches it. Covered.
   - Declared PATTERN changes: none declared.
   - Commit message: no `Pattern-Departure:` or `Loosened-Check:` trailer is needed, and none is present.

**Findings:**

- **F1. MEDIUM, consistency.** `contracts/orchrole/role-run-calls.md:56-57` and `contracts/orchrole/role-chases.md:11` still tell the orch that the circling verbs refuse it while an arbiter attempt holds the stop. They tell it to wait for the hand-on or the deadline. The orch would therefore never make the override this diff adds, so the board entry's goal never happens in the orch's own flow.
  - Evidence: `role-run-calls.md:56` "While the run's arbiter still holds a stop, the circling verbs refuse you and name its attempt and deadline; settle the stop once its hand-on reaches you or that deadline has passed". `role-chases.md:11` "The circling verbs refuse you at a stop an arbiter attempt still holds, until the deadline their refusal names."
  - Fix: reword both so that a settled answer can be recorded with the circling verb over a live hold, which ends the arbiter's attempt. The orch then resumes the run on the hand-on that follows.
- **F2. MEDIUM, consistency.** `contracts/orchrole/role-run-calls.md:102-105` treats a review escalation without the arbiter agent's own hand-on as a fault to investigate. Its list of fault causes is `timeout`, `died`, `missing`, `unparseable`, `precondition`, `api-error`. The new hand-on with cause `overridden`, which follows every override, therefore reads as a fault, and nothing tells the orch to just resume on its recorded decision.
  - Evidence: `role-run-calls.md:102` "A review escalation without the arbiter agent's own hand-on is a fault.", and line 105, the cause list.
  - Fix: name cause `overridden` there as the hand-on of the orch's own override, settled by `lym loom resume` and not a fault.
- **F3. LOW, consistency.** `internal/shedarbiter/doc.go` still describes the old rule in two places:
  - Line 19: "so a verb that admits one settler per stop sees the hold from the agent's first command". The verbs now admit the parent over a live hold.
  - Line 26: "A call ends as a hand-on naming a cause in three cases" does not count the overridden attempt. The new section lower in the same file states it, but the count is now wrong.
  - Fix: reword line 19 so the hold is what the verbs read to tell the arbiter's call from the parent's override, and add the overridden case to line 26 or drop the count.

**Tool calls:**
1. grep for old settler-rule phrases across Go, md and yaml: the docs and stencils outside the diff were not in my context.
2. `shedarbiter/doc.go` lines 10-30, plus a list of the stencils and docs that name the circling verbs: the doc's unchanged lines and stencil callers were not in my context.
3. grep of the orch role files, `docs/overview.md` and the arbiter stencil for hold and settle wording: needed to find the orch's instructions.
4. `role-run-calls.md` lines 50-62, plus grep for "arbiter holds" across contracts and plugins: needed the full stale passage and any other copies.
5. `role-chases.md` lines 5-16, plus the cause lines of `role-run-calls.md`: needed the second stale passage and the orch's cause classification.
6. `role-run-calls.md` lines 100-115: needed the full fault list for the new cause.

I created no throwaway repository.
