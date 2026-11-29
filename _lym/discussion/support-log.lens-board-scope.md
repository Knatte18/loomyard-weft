```yaml
lens: board-scope
outcome: reported
```

Board-scope lens review of the decision record against the board entry, the project and the peers.

**Findings**

1. **MEDIUM · D1 · design.** The rule for "past plan approval" also counts a dependency whose review is still open.
   - The rule reads "a producer that its recipe places after the row carrying `approve_seam: plan`".
   - In `jacquard-recipe.yaml`, Plan-Burler-Review and Plan-Burler-Fix come after Plan-Bouncer, the `approve_seam` row, in file order. Both rows run before approval, on Plan-Bouncer's `on_stuck` ring.
   - So a dependency A whose status reads `running · Plan-Burler-Review` counts as planned while its plan is still unapproved.
   - That breaks goal point 2: "When A's plan is approved, B is released."
   - The row order needs to be the order of the main line from `approve_seam`'s `on_done` onward, not the order of the rows in the file.

2. **MEDIUM · D5 / D8 · design.** Clearing the mark at D5 step 7 lets C start before B's plan is approved again.
   - The entry's bound says "C may plan ahead only once B has passed step 5, so C plans from a plan re-aligned against A's landed code".
   - D5 clears `ahead_of` at step 7 and then sends B to Plan-Burler-Review to carry an amendment.
   - While that ring is open, B has no mark and its status reads Plan-Burler-Review, which finding 1 already lets count as planned.
   - So C can snapshot B's plan before the re-aligned plan is approved.
   - The mark should clear only when Dependency-Await is Done at its pass-through on re-entry, or the amendment route should keep the mark.

3. **MEDIUM · D6 · design conflict with the `dobby-pause-lift-resume` run.**
   - That run's D4 says the dobby "never [resumes] a run the orch holds".
   - It adds hold reasons on pause entries that only a `lym tender resume` naming the slug lifts.
   - The record's D6 resumes every parked run whose dependencies have landed. It is silent on a pause or hold that covers the parked run.
   - Under the peer's design, an orch hold on a parked B would be overridden by D6's resume.
   - D6 should skip a parked run that a pause or hold covers, as `heldByEntry` does for starts through `PauseCovers`.

4. **LOW · Goal / support log · decision.** Does the entry's bullet "Not for now (operator, 2026-11-28)" mean only that the task runs as motif and is stored as a Sketch, or does it cut something from the design?
   - The writer took it as the reason the task runs as motif.
   - The bullet sits under `## Bounds` with no subject, so the parent should confirm that no bound or part is deferred.

**Goal points**

- B depends on A: met (D1).
- B is released when A's plan is approved: partly met, broken by finding 1.
- B runs Plan with A's record and plan, Plan Perch included: met (D4).
- A wait row after B's plan approval parks B until A has landed: met (D5, D6).
- The merge, then the fixer updates B's record and plan: met (D5, D7), through decision entries and the Plan-Review ring.
- B goes on to Webster as today: met.
- One `depends_on` list, and a darn dependency counts only once it has landed: met (D1).
- The board mark: met (D9).
- A parked run holds no run place, session or window, and its pair stays local: met (D6).
- Dobby resumes a parked run ahead of new tasks: met (D6), with finding 3 against it.
- The choice is made up front: met (D2).
- One parked run per chain: partly met, broken by finding 2.
- Only for jacquard, and never for a run whose Discussion still has to run: met (D1, Scope).

**Entries, peers and parent commits checked**

- Project `plan-ahead-chains`: no conflict, since part 1 is built and this task is part 2.
- `dobby-pause-lift-resume` (peer record): conflict, finding 3.
- `fabric-core-merge-landing` (peer): it moves the merge-in code to fabric's core while D5 reuses Parent-Align's merge, so the overlap is text only. No conflict.
- `halt-count-known-gaps`, `weaver-bench-revised` and `arbiter-budget-escalations-task` (peers): no conflict.
- `lym loom peers` lists no parent commits.

**Decision notes**

- No `Decision for pipelined-chain-planning:` note exists on the board, and there was none to reach.

**Tool calls**

- `lym loom peers show dobby-pause-lift-resume --record decision`: my context held only that peer's changed paths, and its record shows how its pause lift and hold rules meet D6's resume.
