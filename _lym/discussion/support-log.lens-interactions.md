```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked every pair of decisions that share state, key, command or ordering, then checked each criterion and constraint against the decisions it touches. I made no extra tool calls.

**Findings**

1. **MEDIUM, D3 with D5, D2 and D1: the task worktree's own `beam.account` can't take effect when the worktree is made.**
   - D3 says a task's worktree files may set `beam.account` and then win for the task's next resolution, and D2 has the worktree's file win over the entry.
   - D5 resolves once, at Worktree-Create. A worktree's local layer doesn't exist until Seed-Child, which comes after Worktree-Create. So no worktree file can affect the resolution at creation.
   - After that, D5 resolves again only when a launch finds no row, and D10's `set` writes the row directly.
   - The route therefore matters only for the launch fill and the board display. A hand-set local `beam.account` also differs from the row the worktree runs under, so D11 would show one account while the run uses another.
   - Seed-Child also rewrites the local layer to equal the run settings, and D1 refuses `beam.account` in run settings. A later Seed-Child would wipe a hand-set value.
   - Fix: either refuse `beam.account` in a task worktree's files, or state that it only feeds the launch fill.

2. **MEDIUM, D7 with D4 and D13: the status line refuses accounts it is now supposed to record.**
   - D7 and D13 run the status line on every account, `default` and unlisted fixed numbers included, recording under the account's value.
   - Today `claudeengine.Claude.RecordStatusLine` refuses any name `claude.accounts` doesn't list.
   - Under D4, `claude.accounts` lists only `auto`'s pool, so `default` and an unlisted fixed number would be refused and record nothing.
   - The record never says the listing check is dropped. D13's criterion `default: [5h: 3%]` would fail under the code as it stands.

3. **MEDIUM, D9 with D10: nothing enforces the hard rule.**
   - D9 and D10 say only the operator's explicit `lym claude account set` changes a fixed row.
   - D10 adds no caller check to `set`, unlike D1's `refuseRunSettingsCaller`. Any agent session in the worktree can run it and move a worktree off its fixed account, which is what D9's hard rule (data bound to one account) forbids.
   - Fix: give D10 a bound, such as refusing `set` from a strand whose name carries a slug and role, or state that the rule rests on agent permissions.

4. **LOW, D2 with D1: a done beam whose worktree still exists has no clear place.**
   - D2 says a done project reads its entry. D1 says a beam's entry holds no value. Today `hubgeom.ParentOf` and `ParentBeam` skip done beams.
   - The record doesn't say whether a done beam's worktree `beam.yaml` is still read.

5. **LOW, D2 with D11: off the owner machine, a task under a beam shows the wrong value.**
   - D2 passes over a beam whose worktree isn't on this machine, so on a non-owner machine a task under that beam resolves its parent's value.
   - D11 says only that the beam's own row shows nothing, so that task's row shows the parent's value marked inherited. That is not what the run resolves on the owner machine.

6. **LOW, D2 with the Constraints section: the two board-read bounds disagree.**
   - D2 bounds the board read at one per chain; the constraint bounds it at one per dobby tick.
   - The per-tick bound is stricter, and only the notes for the plan writer say how to reach it.

7. **LOW, D9 with D5 and D7: the switch during the move off the old naming isn't covered.**
   - A session launched before the upgrade has an `account.json` holding an old account name.
   - D9 records the block under that name and excludes it from the pick, but no current account has that name, so the launched number isn't excluded.
   - The record doesn't cover this.

**Pairs checked**
- D1 with D2 (entry field read as a place): held.
- D1 with D3 (refusing `beam.account` in run settings): held.
- D3 with D5 (worktree file and resolution at creation): broken, finding 1.
- D3 with D2 (worktree file wins over entry): broken, finding 1.
- D1 with D5 (the notice after Worktree-Create): held.
- D4 with D5 (unlisted fixed number, directory check): held.
- D4 with D7 and D13 (status line on unlisted accounts): broken, finding 2.
- D4 with D8 (thresholds and the pool): held.
- D5 with D6 (who writes the rows of the prime, beams and tasks): held.
- D6 with D9 (an `auto` orch switches, and the relaunch keeps the row): held.
- D6 with D9 (a fixed orch waits): held.
- D6 with D10 (`set` refused in the prime and beams): held.
- D5 with D8 (fallback at creation, none at a switch): held.
- D7 with D9 (the recorded number is excluded from the switch): held, apart from finding 7.
- D9 with D10 (who changes a fixed row): broken, finding 3.
- D2 with D11 (display through the lookup): partly broken, finding 5.
- D2 with D1 (done beam): unclear, finding 4.
- D2 with the plan-ahead read: held.
- D2 with the board-read constraint: inconsistent, finding 6.
- D4's refusal with D5 and D7 launches: held, and the open risk names it.
- D10's row with D5's launch fill: held, since a present row is never overwritten.

**Criteria and constraints checked**
- The criteria for D1, D2, D3, D5, D6, D8, D9, D10 and D11 are consistent with their decisions.
- The D13 criterion depends on finding 2.
- The constraints for refusals with a way forward, owner machine, provider seam and the limit wait are consistent.

**Extra tool calls:** none.
