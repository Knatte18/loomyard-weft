```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I tested the record's bounds, guards and claims about existing code by trying to build counterexamples.

**Findings**

1. **BLOCKING — D4: the driver cannot "record a continue" at the hard cap.** `internal/loomcli/circling.go` says `continue` "refuses a round at or past its perch's hard cap, whoever asks". The refusal check is at lines 197-204, and its way forward is to raise the hard cap. So D4's continue is refused whether the driver or the arbiter issues it. D4 has to say how the cap rises by one for that segment, for example a per-run cap override recorded in the run's records and read by `perchHardCap`. It also has to say that the relay rule in `driverules.go:301` reads the raised cap.

2. **MEDIUM — D5: two mechanisms over one class.** The `stopclass` class table already has a per-class lym bound, and `ClassLanding` has `lymBound: 0`. `Settle` therefore sends every landing halt to the orch. D5 adds a separate `landing-rerun` action row and never says how it relates to `Settle`'s bound. A driver that asks `Settle` still gets `orch`. The record should pick one of two fixes: lym bound 1 for transient landing halts at `full`, or the row deciding before `Settle`.

3. **MEDIUM — D5: "once per Finalize visit" is unbounded across a restart.** D4 persists its grant in the run's records, but D5 states no record. A driver that restarts or is handed over after the re-run, which already happened in `finalize-tiers-off-farm` ("handed over to a fresh driver"), sees no trace and grants a second re-run. The fix is to persist D5's re-run like D4's grant, or to count it from `stopcount.CountAtRow`.

4. **MEDIUM — D3: the note slug "run slug + finding id" collides across rounds.** Finding ids restart each round. In `fabric-slug-and-broad-tests`, round 2's F1 and F2 were round 1's F3 and F4, and round 1 had its own F1 and F2. A round-2 ruling on F1 would overwrite round 1's F1 note, a different call. The slug needs the perch and the round number.

5. **MEDIUM — D9 against D2: the fallback hands the orch a call the table no longer seats it for.** D2 moves `darn-from-triage` at `full` from `orch` to `lym`. D9 says that when the triage agent fails, the batch "goes to the orch as a `[dobby triage]` line, as today". The orch's autonomy text is rendered from the table, so at `full` the orch now reads `darn-from-triage` as lym's. It then has no seat to make the darn task, and the fallback dead-ends. The record needs either a cell that seats the orch on the fallback or a stated rule for it.

6. **MEDIUM — D1: a time-based flush mark can skip events.** `hubevents.ReadSpan` reads "at or after since, in time order", and events are stamped when written. Here is the interleave:
   - Event A is stamped at T1 but not yet committed under the board's write lock.
   - Event B, stamped at T2 > T1, is committed.
   - The flush reads B and sets its mark to T2.
   - A commits, and every later read starts after T2, so A is never reported.

   Replay merges by line id can also add lines with earlier times. The fix is a mark by seen ids, or a read window that overlaps the last flush and dedupes by id.

7. **LOW — D1: no bound on who may batch `hand-back`.** `beam.orch_wake_batched` is a per-worktree key settable in `run_settings` under `set-other-key`, which is `orch` at `full`. The orch can therefore batch `hand-back` and delay every run by up to `beam.report_batch_min`. The record states the delay but not who may set the key or that the bound holds only through the chase. `set-triage-keys` is `operator` at `full`, and the new key is a sibling of it. The record should either rule which row covers the new key or accept the gap.

8. **LOW — D9's admission claim is backwards in mechanism.** `boardengine.IsRunAgentSession` treats a strand with no task slug, as an intake or triage agent's strand is, as no run agent. `checkTaskCreation` therefore admits its task creation today with no change. What D9 needs is the opposite guard: a bound refusing writes outside its batch, as the intake record does. Without it the stated bound ("only the notes in its batch, only darn tasks") is unenforced.

**Claims that held**

- D3: a run agent such as the arbiter may file a note. `checkTaskCreation` refuses only task creation, and a note write passes.
- D4's bound that `accept-held` stays `held` at `full`, so no accept passes over a BLOCKING finding.
- D5's claim that the third-halt severe class still fires: `ClassLanding` is `operatorThirdHalt`, and a halt, then a re-run, then a halt gives two halts.
- D5's claim that a busy parent lock is no halt, as the earlier research found.
- D3's ordering: a resume needs a recorded circling verb, and D3 runs the verb before writing `verdict: resume`.
- The `--in-scope` code check covers only the cause and the finding's class, as the Constraints say.
- D1's bound that severe posts are never batched: they go through `Severe.Slack` and are no class of D1.

**Tool calls**

1. `internal/stopclass/stopclass.go` 140-165 and a grep of `internal/loomengine/caps.go`: the record never cited the class table's lym bounds or the cap enforcement.
2. Greps of `internal/loomcli/circling.go`, `internal/shedadapters/circling.go` and `driverules.go` for the cap, and of `internal/hubevents` for merge and order: to test D4's continue and D1's mark.
3. Greps of the arbiter stencil, the shell guard and the board engine: to learn whether the arbiter may write the board.
4. `internal/boardengine/taskguard.go`: the record claimed how the board admits agent writes, and my context lacked the guard's code.
