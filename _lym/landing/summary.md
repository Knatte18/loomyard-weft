# Stall watch: batten halt verbs, lym-set pauses, repeat chases

The study in `docs/research/stall-watch-holes.md` found runs that stood stalled with no one acting on them.
This change fixes three of its five causes in the dobby's stall watch (`internal/dobbyengine`).

## A halted batten run is chased by its own verbs (cause 3)

A halt handed to the orch at a batten run's own row was chased with "settle the halt".
After a recorded parent decision the chase named `lym loom resume` in the task worktree, which resumes the child and not the batten run.
In `tenting-na-without-landlock` the orch read that chase as one it had already settled, and the batten stop stood for 808 minutes.

- Every chase and knock-off post of a batten run's own stop now names the batten run as what stands ("the batten run failed at its own row Run-Shed").
  Its way forward is `lym batten run` or `lym batten goto` from the prime, whatever kind of stall it is.
- The decision tail of such a stop names `lym batten run <slug>` from the prime.
- The line renderers move from `knockoff.go` to the new `chaseline.go`, which keeps `knockoff.go` under the file-length limit.

## A pause lym sets itself is chased once it stands (cause 2)

The pre-push check pauses a run whose branches origin moved, through `tendercli.PausePair`.
That pause was a plain entry, and any pause covering a run held every stall and notice of it,
so `autonomy-executors` stood 66 and then 166 minutes with nothing recorded.

- `pauserecord.Entry` gains `LymReason`, which is set on an entry lym wrote on its own judgment.
  `PausePair` takes the reason, and the pre-push check passes the stop's reason.
  `Coverage.LymReason` carries it only while every live entry covering the slug is such an entry with no hold reason.
  A hold or any pause someone chose clears it.
- The stall watch reads such a pause as a stall of its own, kind `pause`.
  It opens once the pause has stood the quiet window of awake time, and is chased `beam.halt_chase_min` later.
  The chase names the reason, `lym tender resume <slug>`, and `lym tender pause <slug> --hold <reason>` to keep the run held.
  Every other stall of the run stays held under the pause, as before.
- The run notices now also read the child of a run whose batten run halted at its own row, since that halt leaves the child running on.
  Such a run's child notes no halt event and has no quiet notice held back for a nudge,
  because the batten run's own stop and the nudge belong to the stall chase.

## A standing stall is told again (cause 4)

A stall got one chase and at most one knock-off post, and an idle or row-overrun stall got no post.
A chased stall also covered later stalls at its row visit.
So a stall the orch let stand, or asked the operator about, was never raised again.

- A stall that still stands `beam.halt_chase_min` after its last chase is chased to the orch again, and again after each further interval.
  Each repeat ends with `; chase <n>: it still stands since its first chase at <time>`.
  `StallState` records `Chases` and `LastChasedAt`; a record written before this change reads as one chase.
  A repeat always goes to the orch, never to a piecer, and none goes while a piecer works on the stall.
- Where the knock-off row gives lym the step, a stall is posted once it stands an interval past its second chase.
  That holds for every kind, idle and row-overrun stalls included, so a post now comes one interval later than before.
  The post line gains wording for the idle and row-overrun kinds.
  The settlement table's knock-off row text says "after its second chase" to match.
- The orch answers a chase with `lym beam chase-wait <slug> <stall-key> --until <time>`, where `--until` is an RFC 3339 time or a duration.
  `dobbyengine.RecordChaseWait` writes the wait into a new `RunState.ChaseWaits` field of the run's state entry.
  Only the verb writes that field, so the dobby's own whole-memory writes of `KnockOff` never overwrite it.
  It refuses a stall that was not chased.
  The verb tries the dobby of the run's parent, then each ancestor's, then the prime's, since the nearest self-driven worktree's dobby drives a run.
  While the wait stands the stall gets no chase and no post; once it ends, a stall that still stands is chased on the next probe tick.
- The orch's `role-chases.md` names the lym pause stall, the repeats, the later post and the wait verb.

## Design decisions

- A pause lym set does not reuse `HoldReason`, since a hold entry survives a hub-wide resume and stops the run being resumed when it lifts.
  A separate field leaves those semantics alone.
- The pause stall's bound is the run notices' quiet window, the same idle bound the idle stall uses; a zero window opens none.
- A chased stall that a pause holds stays held after the pause lifts and is not chased again: the hold is the answer to its chase.
- Causes 1 and 5 are left to `step-loop-idle-stalled-unbounded` and `piecer-hold-own-run`, and the study's preamble and index entry say so.

## Tests

- Cause 3: rows in `TestKnockOffs_UnsettledHalt` and `TestKnockOffs_ArbiterStall` pin the batten run's chase, decision tail and knock-off post.
- Cause 2: `TestKnockOffs_StallChase` pins the lym pause chase and its bound.
  `TestRunNotice_Conditions` pins the child read of a run whose batten run halted.
  `TestCoverageOf` pins when coverage carries a lym reason.
- Cause 4: the stall chase rows pin the repeats and the post after the second chase.
  `TestKnockOffs_IdleStall` pins an idle stall's repeats and post.
  `TestKnockOffs_ChaseWait` pins the wait and its refusal.
- Existing assertions that counted every chase line now count first chases, through `firstChaseKeys`.
  A stall that is wrongly reopened unchased still shows as a second first chase.
  Rows whose act ran an hour past a chase either stop before the next interval or expect the repeat.

## Merge danger

**Door:** one-way
**Blast radius:** dobby

The pause record and the dobby's state record gain keys (`lym_reason`, `chases`, `last_chased_at`, `chase_waits`) that other binaries read.
Those binaries keep and ignore keys they do not know, so a revert stops the behaviour but leaves the keys in records already written.
If the change is wrong, the orch and the operator get too many or too few chases and knock-offs about stalled runs.
