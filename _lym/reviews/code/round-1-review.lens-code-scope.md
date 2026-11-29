```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal point that asks for it, and checks the reverse.

**Goal points (decision record alone) and `Added after Discussion` entries**
- G1, lift resume: a run whose last stop is the hand-back for the lifted pause, matched by scope, gets a dobby pass though it is not drivable, and the lift stays in the dobby state record until the resume succeeds or the run moves on. Built by C1, C2 and C3.
- G2, hold reason: set on the scope's live entry when one exists, stands through `lym tender resume` with no slug, and is lifted only by a resume naming the slug. Built by C4, C5 and C6.
- G3, bolt-hold replacement: a bolt-hold entry carrying a hold reason is replaced by the dobby's own hold entry when the dobby lifts the bolt-hold. Built by C8.
- G4 (Takes), `--no-wait` on the lift pass's child resume: no change needed. `childStartArgs` in `internal/battencli/wire.go:510` already passes `--no-wait`, and `wire.go:1550` is its only caller.
- G5 (Exports), `pauserecord.Entry.HoldReason` and the tender pause option that sets it: built by C4, C5 and C7.
- Added after Discussion (parent, F37) and Added after Discussion (arbiter): no change builds either one. Both amend D3 and D7, the driver's stop identity and stop record. The `Delivers` line puts the driver rows of D4 in driver-settles-stops, so these entries are outside this task. Not a finding.

**Changes in the diff and what each traces to**
- C1, `internal/dobbyengine/pauselift.go` (new), `RunState.Pause` in `state.go`, and `planLiftPass` and `recordPauseEpisodes` wired into `drivePasses` and `recordOwed` in `passes.go`, with `pauselift_test.go`: traces to G1.
  - `liftResumable` also leaves alone a run whose work reached its parent (`ReachedParent`). That is forced by an existing path: `internal/dobbyengine/leftover.go:81` (`pausedWithWorkOnParent`) already handles such a run.
  - It also leaves alone a run a pause intent still holds (`PausedByIntent`). That is G1's "another pause still covers" in the form of a slug pause's intent.
- C2, `internal/battencli/dobbyreads.go` (`PausedSince`, `PauseHold`, `StoppedAt`, `newestEntryAt`): forced by C1, which reads these fields.
- C3, `internal/dobbyengine/doc.go`: a doc forced by C1.
- C4, `internal/pauserecord` (`Entry.HoldReason`, `Coverage.HoldReason`, the hold case of `heldLine` and of `CoveredError`, `doc.go`, the `record_test.go` rows): traces to G2 and G5. The refusal and held-line wording is forced by PATTERN-refusal-way-forward.
- C5, `internal/tenderengine/pause.go` (`PauseRequest.HoldReason`, the reason set on a standing live entry, `holdNeedsSlugRefusal`) with its `pause_test.go` rows: traces to G2 and G5. The no-slug refusal follows from a hold being "a hold of the run".
- C6, `internal/tenderengine/resume.go` (a no-slug resume keeps entries carrying a hold reason) with its `resume_test.go` row: traces to G2.
- C7, `internal/tendercli` (`--hold` flag, the pause and resume help text, `doc.go`): traces to G5, the tender pause option the orch uses.
- C8, `internal/tenderengine/bolthold.go` (`keepAsHold`, `boltHoldSuccessorCaller`, `BoltHoldReport.Holds`, a replacement entry keeps its hold reason) with its `bolthold_test.go` rows: traces to G3.
  - Keeping the reason when another machine's bolt-hold entry is replaced is forced by G2; without it the hold would be lost.
- C9, the `internal/dobbyengine/catchupwait.go` comment on `syncBoltHold`: a doc forced by C8.
- C10, commit e48bc847c, which re-breaks over-long comment lines: forced by the comment lint over C1–C9.

**Findings**

None. Every change traces to a goal point or is forced by one. Every goal point in this task's `Delivers`, `Takes` and `Exports` is built, or was already satisfied by existing code (G4).

**Tool calls**
1. Grepped `ReachedParent` and `childStartArgs()` callers. My context did not show whether the `ReachedParent` exclusion is forced by an existing path, or which call site carries `--no-wait`.
