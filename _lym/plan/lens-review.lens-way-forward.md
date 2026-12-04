```yaml
lens: way-forward
outcome: reported
```

Way-forward lens: for each refusal, stop or recovery step the cards add, I checked whether the next step it names can succeed from the state it leaves. Seven defects:

1. **MEDIUM — Card 8, D7 (a post while the beam's orch is down).** The triage `Post` can succeed while the orch is down, so a later tick never lists those notes again.
   - Evidence: `internal/orchcli/notify.go:126-128` `NotifyOrchAt` resolves the strand through `OrchStrandOf` → `internal/orchroute/walk.go:26-41` `StrandOf`. That checks only that the orch state records a strand, never `orchroute.Live`.
   - By contrast, `NotifyFromScoped` walks with `nearestOrchStrand(from, OrchLive)` (`notify.go:223`).
   - A crashed or stopped orch whose state still records a strand can get mail that creel accepts. The notes then join the seen set and never come back.
   - The fake `Post` in `TestTriageStep_ListsCoveredNotesByCadenceAndLevel` cannot show this.
   - Fix: gate `hubTriageDeps`' `Post` on `orchcli.OrchLive(worktree)` and fail when it is false.

2. **MEDIUM — Card 2, D2 (a local file the once-per-machine carry fails to rewrite).** The flag line names no next step, and the marker stops any retry.
   - Evidence: the card has `carryAutonomyLevels` behave like `carryAutonomyFull`. In `internal/hubreconcile/reinterpret.go:141-154` that function writes the marker whatever `CarryAutonomyFull` flagged.
   - `internal/dobbyengine/reinterpret.go:172` flags a failed write only as `"%s could not be rewritten: %v"`, with no way forward.
   - Since card 1, that local file holds `true` or `false`, so beam.yaml stops loading in that worktree. The notice tells the orch nothing it can act on, and the next walk does not retry.
   - Fix: leave the marker unwritten when a write fails, or give the flag the way forward `lym config beam --layer local --set autonomy=<new>` in that worktree.

3. **LOW — Card 4, D4 (the accept refused because the level does not read).** The way forward cannot lead to the fix.
   - Evidence: the card wires `circlingDeps.autonomy` from `hubgeom.AutonomyWithRefusal` but keeps only the level and the read flag. The refusal that function returns, naming the file and the value to fix (`internal/hubgeom/autonomy.go:41-43`), is dropped.
   - `circlingWayFull` and `circlingWayFinalizeFull` say only that an accept passes once beam.autonomy reads a level whose verdict is not held. The operator is not told why it does not read, so the step that makes it read is not named.
   - Fix: carry the read's refusal into the message when the level did not read.

4. **LOW — Card 4, D3 `held` (the accept refused at `full`).** The refusal never names the hold the `held` verdict calls for.
   - Evidence: D3 defines `held` as "the orch holds the run and posts its `[operator] held` line" (decision-record.md:61-62).
   - The card's message keeps `circlingWayFull`'s continue and accept-after-a-level-change (`internal/loomcli/circling.go:69`). At or past the hard cap, continue is refused and the accept is held, and the message never names `lym tender pause <slug> --hold`.
   - Only the role text carries the hold step.

5. **LOW — Card 1, D2 (the refusal of an old level in a run profile's block).** It names the wrong place to fix.
   - Evidence: the card words the refusal "run `<set command> --set autonomy=halts` in that worktree, or in the task's run_settings". A profiles.yaml block is a hub-wide file checked through the same `checkTaskSetting` (configreg.go:181 `checkProfiles`/`checkProfilesWrite`).
   - That fix lies in neither place the refusal names. Card 2's walk rewrites profiles, but a hand write of `true` into a profile after the migration gets a way forward that does not apply.

6. **LOW — Cards 6 and 8, D8 (a note whose chain does not read).** Only the dobby log sees it.
   - Evidence: card 8's `triageNotes` marks the note unread and logs once per episode in `chainReads`. D8 keeps such a note out of the line and out of the held set.
   - A permanently refused triage value (card 6's new refusals) leaves the note out of triage for good. No line or orch notice carries the refusal's way forward.
   - Today's `bugNotes` does the same (`internal/beamcli/dobbyintake.go:125-127`), but card 6 adds four keys that can now refuse.

7. **LOW — Card 9 (`TestAutonomyLevels_ComparedOnlyInStopclass`).** The failure names the file and line but not the fix.
   - Evidence: card 9's Intent gives the failure as "naming file and line" only. The scankit enforcement tests name their way out, e.g. `internal/fslink/linkcalls_enforcement_test.go:1-4` ("A link is created through fslink.CreateDirLink…").
   - The message should say to ask `stopclass.Decide`, or to add a row.

Each card checked in turn:
- Card 1's config refusal of `true`, `false` and `unattended`: the next step progresses, except in profiles (finding 5).
- Card 2's carry: does not progress when a write fails (finding 2).
- Card 4's held accept: progresses only through the operator, and names no hold (findings 3 and 4).
- Card 4's budget accept, closed: progresses, since the arbiter hands it on.
- Card 6's triage key refusals: progress through `beamSetCommand` (finding 6 aside).
- Card 8's failed post: retry is not guaranteed (finding 1).
- Card 9's scan test: names no fix (finding 7).

Calls made:
- `configengine.RefusalOfNewerBuild` (`newerbuild.go:62-87`), to check card 2's claim about older builds. The code did not show it, and nothing was found.
- `orchcli.NotifyOrchAt`, `OrchStrandOf` and `orchroute.StrandOf`, to see whether card 8's post checks that the orch is live. They were not in context.
- `orchcli.OrchLive` and `nearestOrchStrand`, to compare with the liveness check the walk uses. They were not in context.
