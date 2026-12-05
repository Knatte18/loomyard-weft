```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I tried to break every bound, guard, ordering promise and claim about existing code in the decision record. Six claims broke (findings below), seven held, one is left open, and the D8 timing source looks plausible.

**Claims attacked**
- D1, "an event committed late with an earlier stamp is still reported once" (the one-interval overlap): **broken**, F2.
- D1, a batched landing clears the owed line at once while the flush reports it: **broken** on a failed flush post, F5.
- D1, `hand-back` and `chase` must wake at once because a chased stall goes severe one `beam.halt_chase_min` later: **held** (`internal/dobbyengine/severe.go:3-6`).
- D1, the flush scopes events by their slug against the board's parent beam: **broken** for triage-agent outcomes, F4.
- D3, `verdict: resume` needs a circling decision recorded first: **held** (`internal/shedarbiter/call.go:487-492`).
- D3, `--in-scope` is checked only for cause `decision` and a decision-class finding: **held** (`internal/shedadapters/circling.go:40-43`). The entry-goal bound is held by the stencil alone, as the Constraint says.
- D4, "every reader of the cap reads the grant": **open**. It is unclear whether the grant reaches Harden-Bouncer's own cap, F6.
- D4, one grant per segment per run survives a restart, because the grant is kept in the run records: **held** as designed.
- D5, "`landingshed` records a typed landing-halt kind", and the Auto-mode line "halt kinds `landingshed` lists": **broken**, F1.
- D5, budget-only halts are transient and safe to re-run: **broken** against `landingshed`'s documented rule, F3.
- D5, "a busy parent lock is no halt, since `parentlock` waits": **held** (`internal/parentlock/acquire.go:1`, an unbounded queue wait).
- D5, the third-halt severe class still fires: **held**, since the re-run halt is counted with the row's other halts.
- D9, the triage agent "skips every note titled `Decision for`": **broken** as a bound, F7.
- D9, the board's run-agent refusal does not block the triage agent: **held** only if its strand name carries no slug, like the intake agent's (`internal/boardengine/taskguard.go:15-17`, `internal/intakeagent/agent.go:28`). D9 does not require that.
- D9, a guard keyed on the agent's record, like the intake guard: **held** as a model (`internal/boardengine/intakeguard.go:58-71`).

**Findings**

F1. **MEDIUM**, design, `_lym/discussion/decision-record.md` D5, and the Auto-mode line on D5.
D5 states as existing a "typed landing-halt kind" and a list of halt kinds; `landingshed` has neither. Landing halts are reason strings sorted by prefix: `HandsBack` checks `strings.HasPrefix(reason, LandingStopPrefix)`, and other halts open with `LandHaltPrefix` or `OwnerHaltPrefix`. The budget-only, memory-pressure, runner-crash and config-refusal halts all share `LandingStopPrefix`, with no kind field. The record must say the kind is new and where it is recorded, and the Auto-mode line's "halt kinds `landingshed` lists" is false.
Evidence: `internal/landingshed/handback.go:10-18`, `internal/landingshed/doc.go:145-151`, `internal/landingshed/finalize_land.go:15`, `internal/landingshed/finalize_owner.go:19`.

F2. **MEDIUM**, design, D1, the flush mark.
The overlap of one `beam.report_batch_min` does not bound late arrival.
An append stamps its line under the board lock and commits at once, so one machine's lines stand in time order. A line arrives late only from another machine, through the background pusher and replay. A failed commit "leaves the line for that pusher's sync", and nothing bounds how long that takes.
Counterexample: a run of the beam is owned by machine B, whose push lags or which is offline longer than one interval. The flush on A has already read past B's stamp, so the event is never reported.
The bound needs a stated basis, such as reading by arrival rather than stamp, or a recorded measurement of push lag.
Evidence: `internal/hubevents/record.go:113-150`, and `internal/hubevents/doc.go` under "Appends" (stamp under the lock, failed commit left to the pusher) and "Replay" (merge by line id).

F3. **MEDIUM**, design, D5, the transient set.
`landingshed` documents that a budget-only gate halts "with no rerun: cutting tests to a time is the writer's design call, which the run's parent settles by sending the run back". D5 makes exactly that halt the one it re-runs, citing one case, and neither addresses the documented rule nor says it changes it.
Counterexample: a package that runs over budget only under load passes on the re-run and lands. The writer never cuts the test, against PATTERN-test-speed's package time budget.
Evidence: `internal/landingshed/doc.go:150-151`.

F4. **MEDIUM**, design, D9 against D1's flush scope.
D9 makes each triage-agent outcome a `lym-settle` event. D1's flush keeps only events whose slug resolves on the board to a run of the dobby's beam.
Today's triage and intake events record an empty slug, so such an event would be dropped.
A darn task the agent made also has no "run" until it is released.
D9 never names the slug or entry its outcome events carry, so the default batched `lym-settle` triage outcomes may never reach the orch.
Evidence: `internal/dobbyengine/triage.go:331` (`recordEvent(hubevents.KindTriage, "", …)`), `internal/dobbyengine/intake.go:148` and `:239`.

F5. **MEDIUM**, design, D1, the flush failure path.
A batched landing clears `landnotice`'s owed line at once, and the flush mark records "the ids it reported". D1 does not say what happens to the mark when the flush's creel post fails.
Counterexample: the orch session is down, the post fails, and the mark advances anyway. Two flushes later the event falls out of the read window. The landing then has neither its owed notice nor a report line.
The bound needs the mark to advance only on a delivered post, or the record must state that a lost line is accepted.
Evidence: D1 text; the owed-line clear sits at `internal/dobbyengine/landnotice.go:182`.

F6. **LOW**, design, D4, the scope of "review segment".
The hard cap is read on more than one path. Code-Review's cap is layered from the risk profile (`withRiskBudget`), and Harden-Bouncer reads its own cap through `hardenHardCap`.
D4 names four readers and does not say whether the grant applies to the Harden-Bouncer segment.
A Harden segment at its cap would then either relay to the operator at once or read a grant its cap reader ignores.
Evidence: `internal/loomcli/riskbudget.go:50`, `internal/loomcli/hardenwiring.go:418-420`.

F7. **MEDIUM**, design, D9, the guard bound.
The dobby builds its triage batch by parent beam, covered, seen and held; nothing filters out notes titled `Decision for`. The new guard admits a darn task made from any note of the batch.
Counterexample: a D3 ruling note naming a hub-wide action lands in a batch, and the agent makes and releases a task from it. Only the stencil stands in the way.
The guard's bound also omits what the darn tasks it makes may carry: run_settings (such as `beam.autonomy`), recipe, depends_on and front.
D9 must state these are refused or allowed, as the intake guard's `judgeIntakeAdd` does for notes.
Evidence: `internal/dobbyengine/triage.go:172`, `:227`, `:290`, and `internal/boardengine/intakeguard.go:125-129`.

**Tool calls**
1. `internal/parentlock` wait and timeout, and the resume order in `internal/shedarbiter/call.go`: D5's lock claim and D3's Constraint lay one hop past the reading manifest.
2. Files that read the hard cap: D4 claims every reader reads the grant, and the manifest held only `driverules`.
3. `internal/dobbyengine/triage.go` batch selection and event slugs: D9's `Decision for` skip and the outcome events' slug.
4. The hard-cap lines of `riskbudget.go`, `arbiterstop.go`, `hardenwiring.go` and `escalation.go`: to check what call 2 found.

I created no throwaway repository.
