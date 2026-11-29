```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changed behaviours force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **`pauserecord.Entry.HoldReason` and `Coverage.HoldReason`.**
   - Readers: `CoverageOf`, `DobbyRuns` (`PauseHold`), `CoveredError`, `heldLine`, `Resume`, `Pause`, `SyncBoltHold`.
   - Doc: `pauserecord/doc.go`.
   - Covered, apart from the ordering clash in F1.
2. **`Resume` with no slug keeps hold entries.**
   - Readers: tendercli resume help (updated), `tenderengine/doc.go` (updated).
   - `contracts/orchrole/role-beams.md:155-156` still says a no-slug resume lifts "your own slug hold alike". That stays true, because the orch's text pauses without `--hold`, and moving the orch onto `--hold` is the other task's work (Exports line). Covered.
3. **`Pause` with `HoldReason`, and a reason set on an already-live entry.**
   - Callers: tendercli `pauseCmd`, `SyncBoltHold` (passes `own.HoldReason`).
   - Docs: tenderengine and tendercli doc.go (updated).
   - `docs/overview.md:887` lists the verb signature without `--hold` (F4).
4. **`keepAsHold` changes a bolt-hold entry's `Caller` to `"dobby"`.**
   - Readers of `Entry.Caller`:
     - beamcli `syncBoltHoldEntries` early return: fine.
     - adoptcli `dropBoltHoldEntriesOnce`: fine, no bolt-hold caller is left.
     - `CoverageOf` Held: becomes false, as intended.
     - `Resume` and `Lift` by ref: fine.
     - hibernateengine and cancelcmd refs: fine.
     - orchengine `isOwnOrch("dobby")`: false, fine.
   - Docs that still say the dobby lifts every bolt-hold entry once the hold clears are stale (F3, F4).
   - The resume refusal `boltHoldRefusal` (`bolthold.go:171-173`) says the dobby lifts the entry. That is wrong for an entry that carries a reason (F3).
5. **`BoltHoldReport.Holds`.**
   - Both callers (`beamcli/dobbydeps.go:236`, `adoptcli/holdcheck.go:434`) discard the report. No reader needs to act. Covered.
6. **`syncBoltHold` doc in `catchupwait.go`.** Updated, covered.
7. **New `RunView` fields and `RunState.Pause` (`"pause"` in the dobby state record).**
   - Reader: battencli `refuseContinuePass` reads only `FullPassOwed`. Unaffected.
   - Written through `UpdateState`, which is tolerant. Covered.
8. **The dobby now resumes a run handed back for a pause once the pause lifts.**
   - `dobbyengine/doc.go`: updated.
   - `contracts/orchrole/orch-role.md:56` still says dobby does not resume a halted or paused run. Not updated (F2).
9. **Commit messages.** No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers, and none is needed: the change is not a bug fix and loosens no test. No PATTERN changes are declared. Covered.

**Findings**

- **F1 — BLOCKING, design.** Location: `internal/pauserecord/record.go:314` (`CoveredError`) and `internal/pauserecord/hold.go:540` (`heldLine`).
  - Both now check `HoldReason` before `BoltHoldCaller`.
  - A bolt-hold entry that carries a reason therefore gets the way forward `run "lym tender resume <slug>"`.
  - While the adopt hold stands, `Resume` refuses exactly that call with `boltHoldRefusal` (`internal/tenderengine/resume.go:144-151`).
  - So the refusal names a step that is itself refused. That breaks PATTERN-refusal-way-forward: the way forward must be reachable, and a test must reach it.
  - Evidence: `record.go:314-317`, `hold.go:540-543`, `resume.go:149-150`.
- **F2 — MEDIUM, consistency.** Location: `contracts/orchrole/orch-role.md:56`.
  - The orch role text says "A halted or paused batten run waits for you, since dobby does not resume it", and names only the reached-parent exception.
  - The diff now has the dobby resume a run handed back for a tender pause once it lifts, so the orch is told something false and may hand-pass a run the dobby is already resuming.
  - Evidence: `orch-role.md:56-59` against `dobbyengine/doc.go:61-71` in the diff.
- **F3 — LOW, consistency.** Location: `internal/tenderengine/bolthold.go:171-173` (`boltHoldRefusal`) and `internal/tendercli/cli.go:262-264` (resume help).
  - Both say the worktree's dobby lifts the bolt-hold entry once the adopt's hold clears.
  - For an entry that carries a hold reason, the dobby now turns it into a hold entry that only `lym tender resume <slug>` lifts.
  - Evidence: `bolthold.go:110-115`, `bolthold.go:172`, `cli.go:263-264`.
- **F4 — LOW, consistency.** Location: `internal/pauserecord/record.go:23`, `internal/pauserecord/doc.go:14`, `internal/dobbyengine/passes.go:73`, `docs/overview.md:887`.
  - The first three still say the machine's dobby lifts every bolt-hold entry once the hold clears. That is now false for one carrying a hold reason.
  - The overview lists `lym tender pause [<slug>] [--grace <seconds>]` without the new `--hold <reason>`.
  - Evidence: the cited lines, and `bolthold.go:110-115`.

**Tool calls**

1. grep for docs and messages describing resume and lift behaviour: the manifest held none of the docs outside the diff.
2. grep for stencils and docs naming tender pause/resume, plus the resume help tail and `isOwnOrch`: needed the stencil set and a `Caller` reader one hop out.
3. grep of the orch role texts and the tendercli/pauserecord bolt-hold docs: these are the readers of the changed behaviour.
4. Read of `orch-role.md:50-70` and a grep of the docs for the no-pass rule: needed the paused-run wording in full.
5. grep for `SyncBoltHold` callers and `BoltHoldReport` readers: needed the readers of the new `Holds` field.
