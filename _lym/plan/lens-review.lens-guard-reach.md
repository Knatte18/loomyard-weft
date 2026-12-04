```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the plan's cards: whether each guard, refusal or branch a card adds can be reached, and whether a guarded site recurs unguarded.

**Findings**

1. **MEDIUM — Card 4, D3/D4 accept-held row in the driver: the unread level is passed as read.**
   - Card 4 makes `goDriver.facts` ask `Decide(ActionAcceptHeld, d.level(), true)`.
   - `d.level()` comes from `stopclass.Level(hubgeom.Autonomy(...))` at `internal/loomcli/drivewiring.go:384` and `internal/battencli/drive.go:383`.
   - `hubgeom.Autonomy` answers `off` on a failed read (`internal/hubgeom/autonomy.go:31-34,107-109`).
   - So a level that does not read reaches the row as a read `off`, not as the row's unread column `full`.
   - The same accept-held row fails closed at the circling verbs (card 4, `AutonomyWithRefusal`) and at the Bouncer seam. At the driver it fails open: the driver does not route the escalation to the operator, so the arbiter may judge it.
   - D3 says each row reads its unread column "when the level does not read". The driver site therefore recurs without the guard the other two sites of the row get.
   - Fix: give `Deps.Autonomy` a read flag, or wire `AutonomyWithRefusal`, and pass it to `Decide`.

2. **MEDIUM — Card 5, `boardView.intakeText`: a level value `Decide` does not know makes it panic.**
   - Card 5 calls `Decide(ActionIntake, stopclass.Level(root.Value), true)` where the code now compares `root.Value == AutonomyFullText` (`internal/boardengine/beammodes.go:355-359`).
   - That switch guards only `root.Unread`.
   - Card 3 says `Decide` panics on a level outside the constants.
   - Card 1 deletes `hubgeom#autonomyTexts` and shows "the read level as its own text". Nothing in either card ensures `root.Value` is one of `off`, `halts` or `full` whenever `Unread` is false.
   - A zero-value `BeamModes` would carry `""` with `Unread` false. That is the render with no modes installed, which `TestRenderToDisk_ReadsTheInstalledBeamModes` implies exists.
   - Today that case shows the manual intake. Under card 5 it panics the board render.
   - Fix: guard with a known-level check, such as `slices.Contains(stopclass.Levels(), …)`, before `Decide`, or treat an unknown value as unread.

3. **LOW — Card 8, D7's "with the beam's orch down the post fails" guard may not be reached by the chosen seam.**
   - `hubTriageDeps`' `Post` goes through `orchcli.NotifyOrchAt`, which resolves the strand with `OrchStrandOf`, a recorded-strand lookup with no liveness check (`internal/orchcli/notify.go:126-128,250-252`).
   - Compare `nearestOrchStrand(from, OrchLive)` (`notify.go:223`), which does check liveness.
   - A stopped orch whose state still records its strand fails only if creel refuses an unlisted strand.
   - The card states "with no strand recorded the post fails" and never says a recorded but stopped orch fails too.
   - If creel accepts or queues the mail, the notes enter the seen set with no live orch receiving them. D7 says the notes "stay fresh for a later tick" while the orch is not live.
   - Fix: check `orchcli.OrchLive(worktree)` before posting, or state and test that creel refuses an unlisted strand.

**Tool calls made**
- Read `internal/boardengine/beammodes.go:340-372`, `internal/orchcli/notify.go:120-140` and `:240-262`, and grepped `nearestOrchStrand`/`OrchLive`. My context did not hold the `intakeText` guard order or `NotifyOrchAt`'s strand resolution and liveness handling.
