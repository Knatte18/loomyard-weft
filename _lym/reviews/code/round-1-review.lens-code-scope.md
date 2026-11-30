```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the decision record's goal points and its `Added after Discussion` entry.

**Decisions** (the board entry under `## Goal`, plus the one added entry):
- **G1**: Trace which state leaves `waitNote` empty for a running run that is waiting.
- **G2**: Make the checklist line name that wait, from the same source `lym loom status` reads.
- **A1** (added entry): The task-branch push that rides out a busy push lock writes a wait record that the Waiting hook reads. It shows as `Finalize: waiting for the push lock <elapsed>` in both `lym loom status` and the checklist.
- **A2** (added entry): The checklist names the driver's network re-step wait from its DriveWait record, instead of "waiting on a resume".
- **A3** (added entry): GitHub merge retries stay out unless they fit the same record with no new mechanism.

**Changes and what they trace to:**
- **C1**: `internal/loomcli/pushlockwait.go` (new record type, path, write, remove, read). `pushRidingOutBusyLock` writes the record at the first busy lock and removes it when the retry ends. The `PushTask` caller passes `pushLockWaitPath(l)` and `time.Now` (`landingdeps.go:554`). Traces to A1.
- **C2**: The `pushLockWaiting` hook, chained into `reviewWaitingFor` after the parent lock wait and before the verify, with the file header updated (`reviewstatus.go:1-3, 195-235`). Traces to A1. The checklist shows it because it runs the same hook for a running run (`checklist.go:189-193`).
- **C3**: `contracts/specs/loom-status-spec.md` adds the push lock wait to the ordered list and adds its render form. Forced by C2, since the spec documents the hook's waits.
- **C4**: The checklist reads the DriveWait record each frame (`checklistInput.driveWait`, `readChecklistDriveWait`, `checklistPoll`). `checklistWaitLine` names the wait for a blocked or failed run, and the command's Long help and doc comments are updated. Traces to A2.
- **C5**: Tests:
  - A `TestPushRidingOutBusyLock` assertion that the record stands during each pause and is gone after the retry. Forced by C1.
  - The `TestPushLockWaiting` table. Forced by C2.
  - A `TestRenderChecklist` row for the driver's network wait. Forced by C4.
- **C6**: The `checklistPoll` doc comment rewords an existing sentence ("Every frame reads the run's arbiter attempts…"). Forced by C4, which adds the sibling sentence about the drive wait record; the rewrap commit `46ec38898` also touches it.

**Per decision:**
- **G1**: Settled by the added entry's rationale: the sighting is not traceable, so the fix targets the waits that write no record. `summary.md` states the same. No code change is owed; A1 and A2 carry the Idea.
- **G2**: Built by C2, which reaches the checklist through the shared hook, and by C4.
- **A1**: Built by C1, C2 and C3.
- **A2**: Built by C4.
- **A3**: No change, as asked. `summary.md` records why the merge retries are left out.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision is built or settled.

Tool calls: none; my inherited context held everything this lens needed.
