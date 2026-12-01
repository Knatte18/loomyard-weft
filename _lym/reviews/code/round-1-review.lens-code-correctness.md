```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes through concrete inputs.

**Functions and branches, the case I ran, and the result**
- `dependenciesHold` / `startsAhead` (`starts.go:88-95`): pending=[] gives no hold and no ahead start. Pending=[a] with PlanAhead=false holds. Pending=[a] with PlanAhead=true does not hold and counts as ahead. Correct.
- `startReady` bound (`starts.go:151,176-178,206-209`): maxRuns=2 with one parked marked run. The first ahead task starts (ahead goes 1→2), the second is held, and a plain task still starts. A spawn failure removes the flight, so a refused first pass stops counting. MaxRuns=0 returns early. Correct for an ordinary task. The open front task gives a wrong result: see F1.
- `heldStart` branch (`starts.go:169`): a task with a refusal, PlanAhead=true and pending=[a] posts the refusal. The same task with PlanAhead=false does not post. Correct.
- `planAheadRuns` / `countsAhead` (`starts.go:410-431`): a listed run that is also in flight as a first pass is counted once. An ended entry is not counted. A first pass with planAhead set and no listed run is counted. A run recorded `OwnedElsewhere` is counted, which is wrong: see F2.
- `startFirstPass` (`starts.go:442`): the flight carries planAhead=startsAhead. Correct.
- `BuildView` (`view.go:154-189`): an ahead task with ahead=2 and maxRuns=2 is AtPlanAheadMax, takes no slot, and a plain task stays free. The front task is wrong (F1). A task held by the hub cap is counted toward ahead (F4).
- `WaitingTask.Ready` (`view.go:91`): deps=[x] with PlanAhead is ready unless AtPlanAheadMax. Correct.
- `dobbyTaskWait` (`overviewdobby.go:145-181`): a ready ahead task gets the "ahead of dependencies" text, and a held one gets the bound reason with no dependency reason. Correct.
- `DobbyRuns` AheadMarked (`dobbyreads.go:342`): an entry off the board leaves it false, and EntryEnded covers it. Correct.
- `planAheadReader.admits` / `judge` (`dobbyreads.go:153-181`): a task recipe that fails to read returns false with a Warn. Jacquard returns HoldsRow true and WritesDiscussion false. Undiscussed tapestry returns WritesDiscussion true, so false. Each pending dependency is checked, then the chain lookup. Verdicts are correct. The episode recovery is wrong (F3), and the order of reads makes the Warn misleading when the setting is off (F6).
- `planned` (`dobbyreads.go:186-197`): a project or note returns false. ahead_of=[z] returns false. "draft" returns false (not a run status). "running · Webster" on jacquard is in PlannedRows, so true. "running · Plan-Burler-Fix" is not on the on_done line, so false. "landing · Finalize" returns true. Correct against the record's literal rule.
- `rows` (`dobbyreads.go:200-209`): the board opens once, at the first recipe read. A recipe name that is not embedded returns an error, which holds with a Warn. Correct.
- `HoldsRow` (`planahead.go:91`): the expanded tapestry finds Dependency-Await inside its Jacquard block. Correct.
- `WritesDiscussion` (`planahead.go:99-118`): on discussed tapestry, BlockPath "Motif" has gate undiscussed, so the row is passed over and the result is false. On undiscussed tapestry it is true. With no discussion seam it is false. Expand refuses name clashes, so keying gates by row name is sound. Correct.
- `PlannedRows` (`planahead.go:124-139`): on jacquard it walks Plan-Bouncer's on_done → Dependency-Await → … → Friction-Reflect (on_done ""), then stops. The Plan and Code burler rings are excluded. The cycle guard holds. With no seam it returns nil. Correct.
- `LookupPlanAhead` (`tasksetting.go:776-785`): nil runSettings falls to the chain. `{beam:{plan_ahead:false}}` gives false. `{beam:{run_watch:off}}` falls to the chain. `"yes"` is refused. A beam value that is not a map falls through silently. Correct. The refusal's way forward is imprecise (F5).
- `checkTaskSetting` PlanAhead branch (`config.go:378-383`): bool true gives "true". The quoted string "true" is refused, as specified. Correct.
- `loomrecipe.Expanded` / `PastPlanApproval` constant swap and `bouncerEntry` constants: same values as before. Correct.

**Findings**

F1 — MEDIUM — design — `internal/dobbyengine/view.go:176-189`
The view shows an open front task that starts ahead as ready, but the start step holds it at the plan-ahead bound.
- `BuildView` skips all slot and bound accounting for `isFront`, so `AtPlanAheadMax` stays false and `Ready()` is true. The view prints "ready to start ahead of dependencies …".
- `startReady` reduces the candidates to `[front]` with pastMaxRuns=true but still runs `if startsAhead(task) && aheadRuns >= cfg.MaxRuns { continue }` (`starts.go:154-155,176-178`). The dobby never starts the task while the view says it will.
- The record asks the view and the start step to read one condition. The `startReady` doc at `starts.go:125` also says the caps do not hold the front start.
- Evidence: `view.go:176-177`, `starts.go:153-178`.

F2 — LOW — design — `internal/dobbyengine/starts.go:429-431`
`countsAhead` counts a listed run the state record marks `OwnedElsewhere`.
- `slotsTaken` exempts such runs (`starts.go:401`), and so does the record's Fact on slot exemptions.
- So a plan-ahead run another machine took over still holds back this dobby's plan-ahead starts, and is counted by that machine's dobby as well.
- `BuildView` repeats this at `view.go:154-159`.
- Evidence: `starts.go:401`, `starts.go:413-417`.

F3 — LOW — design — `internal/battencli/dobbyreads.go:622-623` with `153-160`
The judgment's failure episode is recovered only inside `admits`, and `admits` runs only while the released task has a dependency pending.
- When the dependency lands, or the task starts or leaves the board while the failure stands, `Recover` never runs.
- The stale episode then keeps a later failure for the same slug from logging any Warn.
- Evidence: `dobbyreads.go:622-623`, `dobbyreads.go:156-159`.

F4 — NIT — design — `internal/dobbyengine/view.go:178-187`
`BuildView` increments `ahead` for a plan-ahead task held at `AtMaxRuns`, `AtHubMaxRuns` or `HubUnread`.
- `startReady` breaks at those holds without counting the task (`starts.go:159-160,202-209`).
- So a later plan-ahead task in the view is reported as held on the plan-ahead bound when its real hold is the hub or `beam.max_runs` cap. It is held either way, under the wrong reason.

F5 — NIT — design — `internal/dobbyengine/tasksetting.go:779` via `config.go:382`
For a bad value in the task's run_settings, the refusal's first way forward is `lym config beam --set plan_ahead=…` "in that worktree".
- The task has no worktree yet, because `local=false` renders the worktree-layer command.
- Only the trailing clause names run_settings, which is where the value sits.

F6 — NIT — design — `internal/battencli/dobbyreads.go:166-181`
`judge` reads every dependency's recipe before `beam.plan_ahead`.
- With the setting off, an unreadable dependency recipe still logs "whether a released task starts ahead … is unreadable", although the setting alone decides the hold.

**Tool calls**
1. Run-status state names, `boardengine.RunStatus` writers and the `Expand` doc: needed to check which board statuses `planned` can see and that block-row names are unique, which the manifest lacked.
2. Writers of the board run status: needed to learn which state words reach a dependency's board status.
3. `loomcli/wiring.go` and `battencli/commitstatus.go` status seams: needed to see how a shed state maps to the board status.
4. `runfsm.TransitionState`: needed to see whether a cancelled or failed run's board status could read as on the main line. Failed maps to halted, and cancelled was not settled, so no finding was raised.
