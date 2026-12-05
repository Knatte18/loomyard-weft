```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that also write or read the state each decision touches.

**Paths traced, per decision**

- D1, landing notice: `settleLandNotices` records `KindLanding` only after `Deps.Notice` succeeds, and a failed post stays owed with no cap on retries (`internal/dobbyengine/landnotice.go:165-184`). Under D1 a batched landing clears the owed line at once and reaches the orch only through a best-effort hub-event append. **Breaks**: finding 1.
- D1, hub events: `Recorder.write` stamps each line under the board write lock and commits at once; a failed append is logged and dropped (`internal/hubevents/record.go:116-150`, `internal/hubevents/doc.go` § Appends). The `class` field joins the decoded keys alongside `Kind`. **Survives**: tolerant reads keep older lines.
- D1, digest: `reportengine/digest.go:214-218` sorts lines by `Kind` and is untouched. D8 adds counts per class. **Survives**.
- D1/D9, triage line: `triage.go:331` records `KindTriage` and stays out of the classes, as Scope says. **Survives**.
- D4, cap readers I found:
  - `loomcli/circling.go:193-204`, the hard-cap refusal of `continue`, including the Harden branch `hardenHardCap` at `loomcli/hardenwiring.go:420`.
  - `shedadapters/bouncer.go:171-175,1377-1381`: the bouncer's `HardCap`, set when the bouncer is built from `shedrecipe/entries_bouncer.go:361`; a recorded `continue` at the cap is moved aside.
  - `sheddriver/drive.go:1068-1073`, `AwaitsOperator`, read only when `acceptHeld()`.
  - `arbiterstop/arbiterstop.go:118`, arbiter eligibility for a hard-cap cause.

  These are the four readers D4 names. **Survives**, provided the grant reaches the bouncer's built config and both branches of the circling check.
- D5, readers of a landing halt:
  - `sheddriver/driverules.go:158` builds `HandBack` from `landingshed.HandsBack(producer, status.Error)`, which matches on the prefix.
  - `arbiterstop/arbiterstop.go:197` sets `LandingHalt` by the same prefix.
  - `battenshed/innerrun_binaryrestep.go:72`: batten's binary re-step leaves every hand-back halt alone.

  **Survives** for arbiterstop and batten. **Breaks** for where the kind is kept: finding 2.
- D5, budget-only halts: `landingshed/doc.go:150-151` says such a gate halts "with no rerun", because cutting tests to a time is the writer's design call, which the parent settles by sending the run back. D5's re-run of a budget-only halt overrides that rule, and the record does not mention it. **Breaks**: finding 3.
- D9, triage memory: `advanceTriage` applies the tick to memory before the tick's line goes (`triage.go:140-150`), and `LastTick` feeds the gap bound (`triage.go:20-21,88`). D9 moves the tick record to the agent's conclusion or to the fallback line, and the agent record guards against a second start. **Survives**, though the record does not say how a cadence tick that fires while the agent runs treats notes filed after the batch. I leave that to the walkthrough lens.
- D9, the board's run-agent refusal: `IsRunAgentSession` marks a name with a slug under any role but orch (`boardengine/taskguard.go:12-18`). The intake agent's role is `intake` and its name carries no slug (`intakeagent/agent.go:28`), so its task writes meet only its own guard. **Survives**, provided the triage agent is named the same way. D9's "as the intake agent's guard is" implies this but does not state it.

**Findings**

1. MEDIUM · design · `_lym/discussion/decision-record.md` D1, "A batched landing clears `landnotice`'s owed line at once".
   A batched landing loses the delivery guarantee today's notice has.
   - Today an owed notice is retried every tick until it posts, and only then is `KindLanding` recorded (`internal/dobbyengine/landnotice.go:165-184`).
   - Under D1 the owed line is cleared at once, and the only carrier left is a hub-event append. That append fails on a held lock, a missing Bolt checkout or a commit error, and is then logged and dropped (`internal/hubevents/doc.go` § Appends; PATTERN-hub-events: "a failed write never fails its verb").
   - A failed append therefore means the orch never learns of the landing. D1's bound "holds nothing back from the event record" does not cover an event that never reached the record.
   - Fix: clear the owed line only once the append has succeeded, or keep it owed until a flush has reported it.
2. MEDIUM · design · `_lym/discussion/decision-record.md` D5, "`landingshed` records a typed landing-halt kind on each landing halt".
   The record does not say where the kind is stored for the driver to read.
   - Every current reader of a landing halt has only `shedengine.Status` (State, CurrentProducer, Error) and matches on the reason prefix: `internal/sheddriver/driverules.go:158`, `internal/arbiterstop/arbiterstop.go:197`, `internal/landingshed/handback.go:13-18`.
   - A restarted driver reads the halt from that status alone, so a kind that does not persist beside the status is lost on restart.
   - D5 also bars reading the reason text (its Constraints bullet on PATTERN-sole-parsers).
   - Fix: name the durable carrier of the kind, such as a field in the run's status or a landingshed record the driver reads, and say that it survives a driver restart.
3. MEDIUM · design · `_lym/discussion/decision-record.md` D5, transient set "the gate's only failures are test packages over their time budget".
   D5 makes a budget-only halt transient and re-runs it, but landingshed deliberately does not re-run it.
   - `internal/landingshed/doc.go:150-151`: "A gate whose only failures are test packages over their time budget halts the same way, with no rerun: cutting tests to a time is the writer's design call, which the run's parent settles by sending the run back."
   - The record neither addresses that rule nor says the doc changes with it.
   - Under the re-run, a package that is over budget can land once a lighter load lets it pass on the second try, against PATTERN-test-speed ("a package within the gate's time budget").
   - Fix: either state why a budget-only halt under load is transient and require the `landingshed` doc to say so, or drop budget-only halts from the transient set.

I created no throwaway repositories.

Tool calls:
- Grepped for hard-cap readers across `internal`: my context had no reader of the cap beyond the circling refusal text.
- Grepped `landnotice.go` for the owed line and its functions: my context did not have the landing-notice memory.
- Grepped for where `HandBack` is set and for triage tick recording: my context lacked who builds `HandBack` and `triage.go`'s tick record.
- Read `settleLandNotices` and arbiterstop's eligibility and `CheckStop`: needed to see when `KindLanding` is recorded and how the arbiter reads a landing halt.
- Read batten's inner-run `HandBack` default and grepped for `AwaitsOperator` and landing resume: needed for the second driver path and the awaits-operator fact.
- Grepped for batten's use of `deps.HandBack`: needed to see whether batten's binary re-step would act on a halt D5 re-runs.
