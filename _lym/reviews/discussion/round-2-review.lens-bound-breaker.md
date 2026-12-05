```yaml
lens: bound-breaker
outcome: reported
```

**Task:** bound-breaker lens on the round-2 decision record. I tried to break each claim, bound and guarantee it states.

**Claims attacked**
1. D1: a batched landing clears its owed line only after the hub-event append succeeded, so nothing is lost. **Broken:** a crash between the append and the clear causes a double append (F-BB1).
2. D1: the flush reports another machine's late line once. **Broken:** a crash between the post and the mark write reports it twice; a beam handover or a fresh machine loses it (F-BB2).
3. D1 bound: a batched class delays the orch's sight by at most one interval. **Broken:** a run-level/dobby-level mismatch, or a level toggled off `full`, means no flush ever runs (F-BB3).
4. D1: `landing` is "the landing notice of a run that landed". **Broken:** `landnotice` also sends the ended-without-landing line, and D1 never classes it (F-BB4).
5. D1: "the site … reads `beam.orch_wake_batched`" as a per-worktree `beam.yaml` key. **Broken:** a driver or arbiter in a task worktree reads its own worktree's empty `beam.yaml`, never the beam's (F-BB5).
6. D1: today the dobby's chase posts a standing stall as severe one `beam.halt_chase_min` after its chase. **Held** (`internal/dobbyengine/severe.go:3-6`).
7. D1: run notices record no hub event today. **Held** (`runnotice.go` has no `recordEvent`).
8. D1 rationale: an append stamps under the board lock and commits at once; replay merges by id. **Held** (`internal/hubevents/doc.go:14-22,38-41`).
9. D3 constraint: `verdict: resume` needs the circling decision recorded first. **Held** (`internal/shedarbiter/call.go:487-492`).
10. Constraint: `--in-scope` is checked only for cause `decision` and a decision-class finding. **Held** (`internal/shedadapters/circling.go:119,132`).
11. D4 bound: `accept-held` is `held` at `full`, so no accept passes over a BLOCKING finding. **Held** (`internal/stopclass/actions.go:148-151`).
12. D4: once per segment per run, and a restarted driver never grants a second. **Held**, given the grant is persisted in run records as stated.
13. D5: a busy parent lock is no halt, since `parentlock` waits. **Held** (`internal/parentlock/doc.go:37-51`).
14. D5 bound: one re-run per Finalize visit, "so the landing gate runs again under the parent lock". **Broken** for Parent-Align (F-BB6).
15. D5 rationale: a budget-only halt under load is transient, since the package ran within budget once the load passed. **Weakened:** the re-run fires at once, not after the load passes (F-BB7).
16. D5: the third-halt severe class still fires. **Held:** each halt counts at the row (`stopclass.go` `operatorThirdHalt`).
17. D7: `profile-or-project` counts only when the chain sets autonomy or a triage key. **Held** (`internal/stopclass/actions.go:210-215`).
18. D8: convergence reads `beam.halt_chase_min` "in the run's own worktree". **Broken:** convergence reads finished runs from the prime (F-BB8).
19. D8: convergence counts stops "the orch settled". **Unverified:** the `SettledBy*` constants name no orch, so it rests on history caller labels (F-BB9).

**Findings**

- **F-BB1 — BLOCKING, design, `_lym/discussion/decision-record.md:56-58`**
  - Summary: the batched landing's append-then-clear is not atomic, so a dobby restart double-reports the landing.
  - Counterexample: the dobby appends the `landing`-class event (id A), then dies before it clears the owed line. On restart, `settleLandNotices` still sees `note.owed()`, appends again (id B) and clears. The flush mark holds neither id, so the next mail lists the landing twice.
  - Today's order is post, record, drop: `internal/dobbyengine/landnotice.go:176-183`.
  - D1 states no idempotence key, such as the run slug plus landing commit, for the batched append.

- **F-BB2 — BLOCKING, design, `_lym/discussion/decision-record.md:70-76`**
  - Summary: the "reported once" guarantee breaks both ways.
  - Twice: a crash after the creel post succeeds but before the mark write leaves the ids unmarked, so the next tick re-posts them.
  - Lost: the mark is a `.lym` cache, and a machine without it "starts from the dobby's start time". When the beam moves to another machine by adopt or hand-over, the old dobby exits (`internal/dobbyengine/doc.go:37-38`). Events it stamped `batched` in its last interval, and not yet flushed, fall before the new dobby's start, so they are never reported.
  - The same start-time rule drops another machine's line that is stamped before the dobby started and arrives later by replay. That contradicts "lists every batched event … since the retention bound".

- **F-BB3 — BLOCKING, design, `_lym/discussion/decision-record.md:48-49,61,84-85`**
  - Summary: batched events can be stranded forever.
  - The delivery site stamps `batched` by the run's own level (the `orch-wake` row at `full`). Only "the dobby of a worktree whose level is `full`" holds a flush.
  - Case 1: a task whose `run_settings` sets `beam.autonomy: full` under a beam at `halts`. `ActionSetAutonomy` allows `run_settings`: `internal/stopclass/actions.go:217`. Its landings and settles are stamped `batched`, and no flush ever reads them.
  - Case 2: the beam's level toggles from `full` to `halts` while batched events are pending. The flush stops, so those events are never reported.
  - Either case breaks the bound "delays … by at most one interval".

- **F-BB4 — MEDIUM, consistency, `_lym/discussion/decision-record.md:40`**
  - Summary: the `landing` class covers only "a run that landed". The landing notice also posts the "ended without landing" line (`internal/dobbyengine/landnotice.go:202-203`, `landNoticeOutcome` at :222-227).
  - D1 does not say whether that line is batched by the default `landing` entry or always wakes.
  - A run that ended without landing likely needs judgement, yet under the default it could wait a full interval.

- **F-BB5 — MEDIUM, design, `_lym/discussion/decision-record.md:48-54`**
  - Summary: "the site … reads `beam.orch_wake_batched`" names no worktree or lookup chain.
  - The `lym-settle` sites (the driver for D4 and D5, the arbiter for D3) run in the task worktree. The key is per-worktree and set "in the worktree's `beam.yaml`", while "no run's `run_settings` sets them".
  - So a task worktree's site reads its own unset `beam.yaml` default, never the beam's setting the operator tuned.
  - PATTERN-config-layers requires a per-task setting to be read through `dobbyengine`'s lookup up the project chain. D1 does not name that lookup.
  - Separately, extending the `set-triage-keys` row's text puts the keys under a row whose text reads "in a worktree's beam.yaml or a task's `run_settings`" (`internal/stopclass/actions.go:222`). That contradicts "no run's `run_settings` sets them".

- **F-BB6 — MEDIUM, design, `_lym/discussion/decision-record.md:162,174-176,189`**
  - Summary: D5 sets a kind at "every halt `landingshed.HandsBack` admits". `HandsBack` admits Parent-Align as well as Finalize (`internal/landingshed/handback.go:14-16`).
  - Parent-Align takes no parent lock (`internal/landingshed/doc.go:31`) and has its own budget-only halt "after merging parent branch" (`verifygate.go:642`).
  - D5's re-run "so the landing gate runs again under the parent lock" and its bound "one re-run per Finalize visit" therefore do not describe a transient halt at Parent-Align.
  - It is left open whether such a halt is re-run, and under what bound.

- **F-BB7 — LOW, design, `_lym/discussion/decision-record.md:184-186`**
  - Summary: the rationale's "the package ran within its budget once the load passed" does not support D5's mechanism. D5 resumes at once; in the archived case the orch's resume came 34 s later.
  - The gate already reruns an over-budget package alone, with the cache off, before it records a budget finding (`pattern/PATTERN-test-speed.md:295-297`). D5's re-run is therefore a third run under the same load.
  - Under sustained load it halts again and is handed back. The bound holds, but the claim of transience is unpinned.

- **F-BB8 — MEDIUM, design, `_lym/discussion/decision-record.md:212-213`**
  - Summary: D8 reads `beam.halt_chase_min` "in the run's own worktree". `lym report convergence` runs from the prime only and reads the hub's finished runs from git history (`internal/reportcli/cli.go:92-102`).
  - A finished run's worktree is gone, so the per-worktree key has nowhere to be read from.
  - D8 must name a source that outlives the run, such as the value stamped in the run's records or the parent beam's worktree.

- **F-BB9 — LOW, design, `_lym/discussion/decision-record.md:212-213`**
  - Summary: "the stops the orch settled" rests on the run records naming the orch as settler. `reportengine`'s settlers are judge, shed, tackler, arbiter, alignment, unknown and open (`internal/reportengine/timingstops.go:29-36`). Any other credit comes from history caller labels (`movedOnBy`, :331-360).
  - Whether an orch resume or circling verb leaves an orch label is not pinned in the record. **Unverified:** the caller-label values.

**Tool calls**
- One grep of `internal/parentlock/doc.go`, `internal/shedarbiter/call.go` and `internal/dobbyengine/severe.go`. The context lacked the parent lock's wait rule, the arbiter's resume-precondition order and the chase/severe timing.

No throwaway repositories created.
