```yaml
lens: way-forward
outcome: reported
```

Task: way-forward lens review of the plan's refusals, stops and recovery steps.

**Findings**

1. **MEDIUM**: Card 6, refusal of an override name that does not parse. The way forward is a `--set` that cannot succeed when the bad entry is already in a file.
   - The card's message for a name that does not parse says only "way forward: name a row id … joined by @, as in accept-held@full". It names no unset command, unlike the other two refusals.
   - `CheckResult` refuses any write "whatever the stack gave before it" (card 6, The check). So when a hand-edited file already holds the bad name, a `--set` of the corrected name is refused again.
   - Only `--unset autonomy_cells.<bad name>` clears that state, and the message never names it.
   - Fix: give this refusal the same "unset it with <unset command>" tail as the closed-cell refusal, with the command chosen by `hubFile`.

2. **LOW**: Cards 6 and 12 together. A disallowed entry in a task worktree's tracked beam.yaml blocks that worktree's beam writes, and the named fix is refused to the session that hit it.
   - A task worktree's beam.yaml is a fork-time copy of its parent's (D8 rationale), so a hand-edited disallowed entry in a beam's file travels into its tasks.
   - Card 6's check then refuses every beam write in the task worktree. Its way forward is "`lym config beam --unset` … in the worktree of that file", which is the task's own file at the worktree layer.
   - Card 12 refuses exactly that unset from a task strand (`refuseTaskStrandCellWrite`, both the `--set` and `--unset` paths). A task strand gets a refusal whose next step is itself refused.
   - The operator or the orch can progress, but the message does not say so for a task worktree's file.
   - Fix: when the entry's file is a task worktree's, card 6 should name the operator or the beam's orch as card 12 does. Alternatively, `CheckResult` could skip the worktree layer of a task worktree, whose `autonomy_cells` is never read.

3. **LOW**: Cards 7 and 11, the unread place for an absent beam or ParentOf parent. The way forward "make the worktree of "<slug>" on this machine" names no command, and for a parent owned by another machine it may be unreachable.
   - `AccountBeamAbsentError` (`internal/dobbyengine/tasksetting.go:75-82`) pairs that clause with a `lym board upsert` or `lym config beam --set` alternative. The lookup's unread place keeps only the worktree clause.
   - While the beam or parent stays absent, `accept-held` answers `held` at `full`. Card 11's circling refusal then names that same clause as the only fix.
   - Under PATTERN-owner-machine, a run's parent may live on its owner machine only, so the step may never succeed here and the accept stays refused.
   - D9 names this wording, so this is reported for the record. The card could add that the run's owner machine, as `lym beam autonomy` run there shows, is where the place reads.

4. **LOW**: Card 8, the reader's warning. `cellFailures` warns "naming each" refused override and unread place, but the card does not say the warning carries each one's `WayForward`.
   - A log line naming a refused override without its fix leaves the operator to run `lym beam autonomy` to learn it.
   - Fix: state that the warning carries each entry's way forward, which `RefusedOverride.WayForward` and `UnreadPlace.WayForward` already hold.

5. **LOW**: Cards 9 and 11, the stale operator-alone mark after the operator clears what held the cell.
   - `escalateRecording` writes `awaits_operator` at escalation time (card 4). Unsetting the `accept-held@full` override afterwards does not clear it.
   - `arbiterstop.AwaitsOperator` and the driver's read at `internal/sheddriver/drive.go:822` therefore still route the round to the operator alone, and the arbiter's `Eligibility` still refuses it.
   - The named next step does progress: the operator runs `lym loom circling accept`, which card 11 lets through once the cell reads `orch`.
   - But `decideVerbs`' brief, written while held, still tells the orch "none … report back to your parent session". Card 9 does not say the operator must run the accept themselves rather than the orch.
   - Fix: state in `operatorSettles` or `decideVerbs` that the operator runs the accept, since the orch is not re-notified.

**Per refusal**

| Refusal or stop | Next step | Progresses? |
| --- | --- | --- |
| Card 6, closed cell | unset | yes |
| Card 6, disallowed verdict | set or unset in the entry's own file, `--layer default` from the prime for the Bolt file | yes, from the prime or the owning worktree; finding 2 for a task file |
| Card 6, name that does not parse | name a row id | no when the entry is already on disk (finding 1) |
| Card 7, unread file | fix the path | yes, by hand |
| Card 7, absent beam or parent | make the worktree here | finding 3 |
| Card 11, unread level | fix `beam.autonomy` | yes |
| Card 11, unread place | that place's fix | as finding 3 |
| Card 11, override | unset in its source | yes |
| Card 11, `circlingWayExtraRound` | accept, hand-on or continue | yes |
| Card 11, `RoundHeld` note | change the cell, settle, then `lym tender resume` | yes |
| Card 12, task strand guard | the operator or the beam's orch writes in the beam's worktree | yes |
| Card 9, `operatorSettles` | change the override or the unread beam.yaml, then accept, or raise the cap and continue | yes; brief noted in finding 5 |
| Card 1 | removes a refusal and adds none | nothing to check |

**Tool calls**

- Read the `TurnEnd*` users, `AccountBeamAbsentError.Error` and the start of `hubwide.go`. My context lacked the absent-beam wording and the hub write guard's text.
- Read `hubWriteRefusal`, the stencils that run `lym config beam`, and the ParentOf note in hubgeom. My context lacked who can run the default-layer fix and whether run agents write beam config.
