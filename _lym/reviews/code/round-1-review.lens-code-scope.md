```yaml
lens: code-scope
outcome: reported
```

Restating my task: the code-scope lens. I traced each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Per change: what it traces to**

The answer key is the decision record alone. Its goal points are the `## Goal` Delivers and Exports clauses, labelled G1–G11 below. The record has no `Added after Discussion` entries.

- **C1** `contracts/orchrole/role-autonomy.md` Chases section: each kind with its action, the cover rules and the never-posted slow kinds → G9 (and the documented side of G4, G5 and G6).
- **C2** `internal/dobbyengine/doc.go` package doc on places, covers, chase-line content and the end of a cover after a pause → forced by C4, C6 and C7.
- **C3** `internal/dobbyengine/runstall.go` `readRunningStalls`: a new stall takes `stallPlace(child)` → G4.
- **C4** `severe.go` `stopWayForward`, `battenStopWayForward`, and the arbiter and unsettled `chaseLine` branches naming "since <RFC3339>" and the way forward → G2.
- **C5** `severe.go` `StallState.Place`, `StallState.CoveredAt` and the `sameStall` comparison → G4 and G1 (the cover survives a restart).
- **C6** `severe.go` `coverStall` and the `severeRun` loop that calls it → G4, G5 and G6.
- **C7** `severe.go` `readRunStall` returning every stop stall, and `stopstall.go` `readStopStall` returning arbiter and unsettled stalls together → G4 (the arbiter and `settle: orch` halt stalls must stand side by side for a cover to apply).
- **C8** `chaseStall` and `chaseLine` taking `severeStop` in place of `ChildReading` → forced by C4, which needs `stop.battenRun`.
- **C9** `severe_test.go`, with changes of two kinds:
  - The edits to the arbiter and unsettled rows follow from C4.
  - The removed `AnOrphanedAttemptBesideAHaltStampedOrchIsChasedAsTheArbiterStall` row is folded into the new test, a change forced by C7.
  - `TestSevereHalts_ChasePrecedence` and `postKeys` → G11.
- **C10** commit `7a941a95c` rewrapping comment lines → forced (the comment lint on the touched comments).

No change is unrequested.

**Per goal point: the changes that build it**

- **G1** Each new kind runs on the probe tick under `true` and `full`, and a restarted dobby repeats no chase or severe post → the kinds already ran on the probe tick before this diff (Takes). This diff adds C5, whose fields persist the cover, and test row `AnArbiterChaseCoversTheOrchHaltAtItsStopAcrossARestart`.
- **G2** Each chase line names the run, what is stuck, since when and the action → C4. The idle, gate, verify and overrun lines already named their since time and action.
- **G3** Severe kinds and slow kinds → the existing `slowKind` and the never-post branch in `chaseStall`, now applied by C6.
- **G4** A chase of a severe kind covers every later stall at its stop or row; a slow chase covers only slow kinds → C3, C5, C6 and C7.
- **G5** Covered stalls are chased on their own interval once the cover ends → C6 (`LiftedAt = now` when a cover ends).
- **G6** A covering stall a pause held covers nothing after the lift, and its covered stalls are chased from the lift → C6 (the `by.HeldAt.IsZero()` check) together with the existing `liftStall`.
- **G7** A chased stall leaves the memory when it ends → `next.Stalls` is rebuilt from each tick's reads, an existing behaviour C7 keeps.
- **G8** The three existing kinds stay on wall-clock intervals → `stallElapsed` is unchanged.
- **G9** The Chases section names each new kind with its action → C1.
- **G10** Exports: no new symbol → see finding 1.
- **G11** The tier0 test the criterion names → C9. Whether each criterion row really exercises its claim belongs to the tests lens.

No goal point is left unbuilt.

**Findings**

1. **NIT** · `scope` · `internal/dobbyengine/severe.go:200-232` · The Exports clause says "No new symbol", but the diff adds two exported fields to the exported `StallState`: `Place` (`json:"place"`) and `CoveredAt` (`json:"covered_at"`). These are the state-record fields G1 and G4 need for the cover to survive a restart, so they follow from goal points the record asks for. I read the clause as covering functions and types, not record fields. This finding notes the textual gap only. Evidence: `severe.go:200-203` and `severe.go:230-232`, against decision-record.md:7.

I made no tool calls and created no throwaway repositories.
