```yaml
lens: fix-way-forward
outcome: reported
```

Task: check, through the fix-way-forward lens, that every refusal, next step, row or test the fix added can be reached and leads to progress.

1. MEDIUM: an unreadable login keeps notes from the operator for good, though D13 says "for that triage pass".
   - Changed text: D13, "A login that does not read, whatever the token's source, leaves every listed note for the operator for that triage pass", next to "each note is mailed once" and "A note is marked as mailed only once the send succeeds".
   - Evidence: in a pass where the login does not read, every note goes out in a line that sends successfully, listed apart, so each is marked as mailed. When the login reads again on a later pass, those notes are never listed again. "For that triage pass" implies they come back for triage later, and they never do.
   - The text needs to say one of two things: either such notes are not marked as mailed, or leaving them to the operator is permanent.

2. MEDIUM: D13's per-note autonomy step has no stated way to find a note's beam.
   - Changed text: D13, "a bug note whose parent beam's `beam.autonomy` resolves to `full`, read per note through `dobbyengine.LookupAutonomy`", and the AC row "a bug note under a beam at `true` is not mailed".
   - Evidence: `LookupAutonomy` takes a `TaskSettingChain`, whose `Anchors` are "the anchor directories of the task's worktree and of each worktree above it" (`internal/dobbyengine/tasksetting.go:22-32`). A note has no worktree, and the record never says how a note's parent beam, and so its chain, is found.
   - As written, the step cannot be carried out. The test row cannot be built either, because nothing says what places a note "under a beam".

3. LOW: the owner-machine refusal sends an off-machine orch to a machine it cannot reach.
   - Changed text: D10, "The verb refuses off the prime's owner machine, naming that machine as the way forward", next to "Any orch of the hub may run it".
   - Evidence: an orch on another machine cannot move to the owner machine, so naming the machine leads nowhere for that caller.
   - The refusal should name a step the caller can take: ask the prime's orch, or the operator on the owner machine.

Out of my lens (premise check, for the fix-claims or fix-proposal lens): `intakeList` skips every issue a board entry already records (`internal/boardcli/intake.go:189-205`). So an issue that was imported but whose close failed is not listed again. The F14 premise, and the D11 failed-issue set built on it, mostly target a case the listing already excludes.

Tool calls:
- Read `TaskSettingChain` and the "recorded" lines of `internal/boardcli/intake.go` to check whether D13's per-note lookup can be carried out. My context held only `LookupAutonomy`'s signature.
- Read `internal/boardcli/intake.go:185-215` to see how the listing treats issues a board entry records. My context lacked it.
