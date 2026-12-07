```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the board entry's goal points.

**Decisions** (the decision record holds no plan and no `Added after Discussion` entries; the goal points come from the board entry's `## Idea`):
- **G1:** find which loop reads every process's cgroup.
- **G2:** read it once per process, or only on a change, so the daemons stop spending CPU on it.

**Per change:**
- **C1** `internal/areaengine/inside.go`, `file.go`, `doc.go`: adds `AreaJudge`, extracts `eachScope` and `heldScopes`, and moves `Proc.IsAreaHub` beside the scans. Traces to G2.
- **C2** `internal/hubregistry/hubregistry.go`, `doc.go`: `Records.AreaOff` becomes `func() AreaCheck`, one check per read or write, and `Live` shares one check across both records. Traces to G2.
- **C3** `internal/areacli/hub.go` `findAreaHub`: one judge for the whole ancestor walk. Traces to G2.
- **C4** `internal/shuttleengine/claudeengine/machineusage.go`: takes `hub.Area` from `Live` instead of judging each hub again. Traces to G2.
- **C5** the test stubs in `cmd/lym`, `creelcli`, `hubregistry`, `machinecli` and `slackcli`: forced by C2's signature change.
- **C6** the new `AreaJudge_JudgesEveryHubByOneReadingOfTheProcesses` row in `internal/areaengine/inside_test.go`: tests C1, so it is forced by a traced change.
- **C7** the outcome lines in `docs/research/area-outside-needs-survey.md` and `docs/research/README.md`: forced by `PATTERN-research-preamble`, since the change claims to act on the study's question 8.
- None of the changes trace to no decision, so there is no unrequested scope.

**Per decision:**
- **G1:** C1 and C2 name the per-hub judging in hubregistry's passes as the loop. Nothing in the diff shows that this loop is the one that produced the walk's reads (see the finding).
- **G2:** C1–C4 build it partly. Scans fall from one per hub to at most one per pass. A creel daemon operation still makes several passes.

**Findings**

1. **MEDIUM, scope.** Location: `_lym/landing/summary.md:9`, against `internal/hubregistry/hubregistry.go:277`.
   G1 is not shown to be built: the loop the change cuts may not be the one that read cgroups millions of times in the survey's walk.
   - The cause relies on "many stale entries" in the walk's registry.
   - The walk ran on a fresh temp home (`docs/research/area-outside-needs-survey.md:67`, "The user's home is a fresh temp directory"; `internal/areacli/survey_linux_test.go` `newSurveyWalk` uses `rig.home`). Its area registry held only the rig's one hub, recorded by `RecordArea` at area start.
   - With one entry, a pass made at most one scan before the change and makes at most one after, so the walk's count would not drop.
   - That hub's area file exists and its switch is on, so `AreaOn` (`internal/areaengine/config.go:85`) answers true and no scan runs at all.
   - No count or trace ties the 1.86 million creel-daemon reads to this path.
   - Fix: identify the call site that produced the walk's reads, from the raw trace or a re-run with counts, and cut that one, or state the evidence that ties this path to the walk.

2. **MEDIUM, scope.** Location: `internal/creelcli/hubdirectory.go:126-190`, against G2.
   One daemon operation still makes several whole-machine passes. Each of `Lookup`, `Geometry` (through `recorded`, then `Find`, then `Live`), `RepositoryName` and `Startable` opens its own pass, and each pass asks for a fresh check.
   - A cross-hub receive makes three scans (`internal/creelengine/receive.go:133,260,282`).
   - Each outbound attempt makes two (`internal/creelengine/outbound.go:338,345`), repeated on every retry.
   - `creelcli` `lookupHub` and `hubGeometry` add one more each, through `IsAreaHub` after `Lookup` or `Find`.
   - So "once per process" holds per pass, not per daemon operation.
   - Fix: share one check across the records calls of one daemon operation, or settle in the answer key that one scan per pass meets G2.

No tool calls made. No throwaway repositories created.
