---
verdict: APPROVED
findings:
  - id: F1
    carries: F6
    severity: LOW
    class: decision
    location: internal/boardcli/triagestart.go#triageWorktree
    summary: triageWorktree refuses a worktree that is neither the prime nor a beam, a refusal D8's bound does not list; the parent holds this finding and no added entry settles it
    fix: "Leave the code in place and defer to the run's parent, who records an added entry that settles it. The two choices are: accept the extra refusal, or drop it and let the verb start an agent there. The arbiter's ruling arbiter-r1-493d46 (2026-12-18, on F6 at round 1) says: Keep the refusal in triageWorktree of a worktree that is neither the prime nor a beam. Its premise holds in the code: triageWorktree in internal/boardcli/triagestart.go refuses when fabricengine.ReadOriginFor finds no beam origin, and only the prime's or a beam's dobby runs concludeTriageAgent over the triage record. A held finding is resolved only by an added entry's title, so it stays open until the parent records one."
prior:
  - id: F1
    status: resolved
    answer: runLymVerb in internal/beamcli/lymchild.go now logs `beamcli - a lym child ended` with the dir, verb, exit code and error after command.Run.
  - id: F2
    status: resolved
    answer: Write in internal/triageagent/record.go now calls state.WriteJSON, and the AnOlderBuildsRecords table holds the row AKeptAgentReplacesARecordThatDoesNotDecode.
  - id: F3
    status: resolved
    answer: "Fixed-differently, and the reason holds. sweepStep marks every slug swept when the verb answered a refusal other than agent-live, and marks nothing when the child printed no envelope. ARefusedSweepStartWaitsOutTheTriageWait checks one start inside the wait and a second past it."
  - id: F4
    status: resolved
    answer: "Fixed-differently, and the reason holds. lymChildTimeout is 10 minutes, past two launches of 90 seconds each, and command.WaitDelay bounds the wait on output that a left-behind process holds open. Both callers go through runLymVerb."
  - id: F5
    status: resolved
    answer: TestStart's subtest ARecordThatDoesNotWriteAfterTheLaunchStopsTheStrand puts a directory at the record path after the launch and asserts an error and strand-1 stopped.
  - id: F6
    status: open
    answer: The parent holds it, and no added entry since the previous round settles it. The arbiter's ruling is quoted in the carried finding.
  - id: F7
    status: resolved
    answer: "Fixed-differently, and the reason holds. The verb names refusal worktree-level, and postTriage rebuilds the line with triageLine(false, ...) for that refusal only. The AStartRefusal row OfTheWorktreesOwnLevelPostsTheLineAskingForProposals checks the rebuilt line."
  - id: F8
    status: resolved
    answer: triageStart refuses a repeated slug before the board read, and TestTriageStart's APayloadListingANoteTwiceIsRefused checks it.
  - id: F9
    status: resolved
    answer: The stencil header now says it is filled through internal/triageagent's Prompt.
  - id: F10
    status: resolved
    answer: The Offered and Pending comments in internal/autonomyengine/relay.go now describe the revised key.
  - id: F11
    status: resolved
    answer: The change description's blast radius reads dobby.
  - id: F12
    status: resolved
    answer: The change description now says the triage step posts the refused line, and the sweep step posts nothing, logs and records the notes as swept.
  - id: F13
    status: resolved
    answer: internal/triageagent/agent_test.go no longer holds ASecondStartIsRefusedWhileTheRecordStands.
  - id: F14
    status: resolved
    answer: Both doc comments in internal/dobbyengine/triage.go name TriageReleases.
  - id: F15
    status: resolved
    answer: The no-note refusal now says the orch puts the notes to the operator through the channel the notes' level gives.
---

This is an incremental round.
I checked every fix against the changed hunks, read the three focus areas whole, and ran `lym gate test ./internal/triageagent ./internal/dobbyengine` at tier0: 1394 passed, 0 failed.
I found no new BLOCKING defect in the changed hunks.
One finding stays open: the parent holds it.

### [LOW] The refusal of a worktree that is neither the prime nor a beam awaits the parent's added entry

**Location:** `internal/boardcli/triagestart.go#triageWorktree`
**Issue:** D8's bound does not list this refusal.
The arbiter's ruling arbiter-r1-493d46 keeps it, and the code bears the ruling's premise out: no dobby outside the prime or a beam concludes a triage record.
Under the held-finding rule, though, only an added entry's title resolves the finding, and no entry has been added since round 1.

## Focus verdicts

**runLymVerb and its callers.**
The spawn and the end are both logged through `internal/logger` at Info.
The child is named through `selfexec.LymBinary` and waited on by `command.Run`, so PATTERN-child-processes holds.
The child is bounded by `lymChildTimeout` (10 minutes) and `WaitDelay` (10 seconds).
A kill from the bound or from the dobby's cancelled context comes back as an error with no envelope, and each caller handles it as follows:

- `readReleaseOffers` returns the error, and the offer step tries again on a later tick. The verb writes nothing, so no state is left half-written.
- The sweep step records nothing and logs the failure once per episode. On the next tick, if a record stands, `triageAgentStands` holds the sweep.
- The triage step posts the line with the error quoted.
  - If the kill lands mid-launch, before the record write, `Start` never writes a record. The launched strand is left unstopped until its own end, and the board refuses its writes, because `checkTriageStrand` refuses a strand that no record names.
  - If the kill lands between the record write and the print, the agent stands on a record that the dobby concludes later, while the orch has also received the line. That window lasts only as long as the encode and print.

Both cases are narrower than a gating defect and do not corrupt the board, so they raise no BLOCKING finding in this incremental round.

**sweepStep and postTriage after a refusal.**
The triage step handles each refusal as follows:

- agent-live holds the line, and its notes stay fresh.
- no-note drops the line and marks every note listed.
- worktree-level posts a rebuilt proposal line.
- Any other refusal posts the module line with the refusal quoted.

A posted line marks its notes listed, so a refusal that does not clear by itself is not re-run once the post goes out.
It is re-run on each tick only while the post itself fails, which is the same retry the line had before this change.
The sweep step marks every slug swept for any answered refusal but agent-live, so a lasting refusal waits out `beam.triage_wait_h`.
A child that printed nothing marks nothing.
Notes the verb left out are marked listed or swept in both steps.
No candidate is dropped without being recorded, and none is re-run on every tick.

**triageagent record handling and the older build's entry.**
`runTriage` concludes before the triage step.
`standingTriageAgent` therefore removes a record that does not decode, or one that names no deadline or no attempt directory, before any line reads `triageAgentStands`, and no line is held across ticks.
A kept state entry is written over such a record with `state.WriteJSON`, so it no longer blocks the carry-over.
A record write that fails after the launch makes `Start` stop the strand and return an error, and the verb then refuses with no record left.
Tests cover each case: the `AnOlderBuildsRecords` rows, including an undecodable record with and without a kept entry, and TestStart's `ARecordThatDoesNotWriteAfterTheLaunchStopsTheStrand`.
