```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. What the diff's changes force outside the lines it touches.

**Set per change**

1. **A piecer's reach in the tender check** (`callerOf`, `refuseCaller`, `refuseOutsideOwnReach`, `refuseCallerIn`)
   - Callers: `pauseCmd`, `resumeCmd` and `reviveCmd` through `refuseCallerIn`; `reapCmd` through `callerOf`. Covered: a piecer keeps `agent: true`, so a reap is still refused.
   - `hibernateengine.refuseCaller` is a separate function. Not affected.
   - Tests: `TestPauseAndResume_ApplyTheCallerRules` and the `cli_test.go` file header. Covered.
   - Package doc, `internal/tendercli/doc.go` "Callers": the piecer lines are added, but two later sentences are left wrong. **Not covered (F2).**
   - `docs/overview.md` tender entry, lines 1190-1192, which states the caller rules. **Not covered (F1).**
   - Command help states no pause, resume or revive reach. The `reap` help says an agent asks its parent, which still holds.
   - Piecer stencil and `piecerVerbs`: the command forms name the run's slug and match the new reach. "Run only these verbs" leaves `resume` by tender unnamed, which contradicts nothing.
   - `stopclass` rows and the `docs/overview.md` rows at 2529 and 2712-2718: they name the verbs and now hold true. Covered.
   - Orch role files and the autonomy stencils speak of the orch's own holds. Not affected.
   - Research report and index: preamble and entry updated together, body left as it was. Covered.
   - Readers of a pause entry's `Caller` compare it with the Bolt hold's caller, the orch's own name or an exact entry reference. A piecer's name is read correctly.
   - Event actor: `recordSettle` takes the strand name, which `internal/hubevents` already handles in the `ly:alpha:piecer` case. Covered.

2. **`TriageAgentShuttle` replaced by `NamedAgentShuttle`; `PiecerDeps.Shuttle` retyped**
   - Implementer `runnerAgentShuttle`, both wirings in `internal/beamcli/dobbyagents.go` and both test fakes. Covered; `go vet` of the packages printed nothing.
   - No reference to the old name is left in code or docs.

3. **`PiecerState.Strand`, key `strand`**
   - Writer `startPiecer`; reader `PiecerRun`; rewrites go through `UpdateState`, which keeps unknown keys, so PATTERN-tolerant-records holds.
   - Field comment and the package doc of `dobbyengine`. Covered.

4. **`hubgeom.DobbyStatePath` and `namedDobbyBeamDir`**
   - `TriageRecordPath` callers in `retrocli` and `boardcli`: path and error text unchanged. Covered.
   - `DobbyGeometry.StatePath` gives the same path. Covered.

5. **Rule documents**
   - No PATTERN entry or `pattern/` file states the tender caller rules, and the directive declares no PATTERN changes. Nothing to land.

6. **Commit messages**
   - `Root-Cause:` names the defect the diff removes. There is no departure or loosened-check trailer, and none is needed.

**Findings**

**F1. MEDIUM, scope. `docs/overview.md:1190`**
- Summary: the tender entry still says "An agent may pause, resume or revive only its own pair" and lists the beam orch and sandbox exceptions, but not the piecer, which now reaches the run it was started for and has no own-pair reach.
- Evidence: `docs/overview.md:1190-1192`, against `internal/tendercli/cli.go:116-124` and `internal/tendercli/doc.go:16-20`.
- Fix: after line 1190, add a sentence such as "A piecer may pause, hold, resume or revive only the run it was started for, which the check reads from the state record of the dobby that started it."

**F2. LOW, consistency. `internal/tendercli/doc.go:24`**
- Summary: two sentences in "Callers" no longer hold for every caller they cover.
- "A hub-wide call, or one naming another slug, is refused with the way forward of asking its parent session": a piecer's refusal names writing an escalate verdict instead.
- "When the call's beam-chain read failed too, the refusal names that failure instead": this now also holds for a failed read of the piecer's record.
- Evidence: `internal/tendercli/doc.go:24` and `:28`, against `internal/tendercli/cli.go:119`, `:124` and `:98-101`.
- Fix: add that a piecer's refusal names writing an escalate verdict, and change "beam-chain read" to cover the piecer's record read too.

**Tool calls**
1. Grep for the old interface name, other caller-rule statements, readers of a pause entry's `Caller`, and tender mentions in stencils, specs and patterns. My context held no search of those readers or of `contracts/specs` and `plugins`.
2. `ActorFromEnv`, the writers of settle events, and other statements about a piecer's hold. My context lacked how a piecer's now-successful hold is recorded.

No throwaway repository was created.
