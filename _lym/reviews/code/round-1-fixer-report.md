---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Recording the notes as swept on every error would also hide them for beam.triage_wait_h after a child that printed no result (killed at its time bound or at shutdown). The notes are recorded only when the verb answered a refusal, other than agent-live."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed 2 minutes is shorter than a shuttle start may take (two launches of startup_timeout_s 90), so it would kill a sound start mid-launch. The bound is 10 minutes, and command.WaitDelay also bounds the wait on output a left-behind process holds open."
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Rebuilding the line on every refusal would turn a one-off failure, such as no window, into a proposal to the operator, though the orch may still bundle the notes. The verb now names the worktree-level refusal (refusal worktree-level), and the line is rebuilt for that refusal alone."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

## Changes

- F1, F4: `internal/beamcli/lymchild.go` logs the child's end, bounds its run and bounds the wait on its output.
  No test covers either change.
- F2: `triageagent.Write` uses `state.WriteJSON`.
  New row `AKeptAgentReplacesARecordThatDoesNotDecode`; it failed with the old `UpdateJSON` write restored.
- F3: `sweepStep` records a refused start's notes as swept.
  New subtest `ARefusedSweepStartWaitsOutTheTriageWait`; it failed with only the no-note condition restored.
- F7: new `triageagent.RefusalWorktreeLevel`, set by the verb; the dobby posts the proposing line for it.
  New `AStartRefusal` row `OfTheWorktreesOwnLevelPostsTheLineAskingForProposals`; it failed with the line rebuild removed.
  The assertion in `APrimeWhoseOwnLevelRunsNoModuleIsRefused` now names the refusal kind; it failed with the kind left out of the output.
- F8: the verb refuses a repeated slug.
  New subtest `APayloadListingANoteTwiceIsRefused`; it failed with the check disabled.
- F5, F13: new subtest `ARecordThatDoesNotWriteAfterTheLaunchStopsTheStrand`, which failed with the `StopStrand` call removed.
  The duplicate refusal subtest is deleted.
  The finding's unverified fact holds: the write fails over a directory at the record's path.
- F9, F10, F14, F15: comment, stencil header and message wording.
- F11, F12: `_lym/landing/summary.md`; `lym loom validate-description` passes.
- Docs that describe the changed behaviour: `internal/dobbyengine/doc.go`, `internal/boardcli/doc.go`, `docs/overview.md`, the verb's help.

Tests after the last change: `lym gate test --guards` and `--tier 1` over `boardcli`, `triageagent` and `dobbyengine` passed.
`beamcli` and `autonomyengine` passed both before the self-check changes, which did not touch them.

## Self-check

- fix-code-correctness, LOW, stale failure message in `sweepStep`: fixed.
- fix-code-correctness, LOW, assertion that could not fail in the new `agent_test.go` subtest: fixed (removed).
- fix-code-consistency, LOW, `TriageState.SweptAt` comment: fixed.
- fix-code-consistency, LOW, `boardcli` package doc lacks the repeated-slug refusal: fixed.
- fix-code-consistency, LOW, `TestTriageStart` header comment: fixed.
- fix-proposal, MEDIUM, one-off start failures hide notes for the whole wait: fixed differently.
  A run with no output now records nothing.
  A failure the verb answers, such as no window, still records the notes, since the output does not say which refusals last.
  Not changed: the lens reports that a start waits while a pause covers the worktree, so the 10-minute bound would cut it off
  and a triage line would then go to the orch with the failure quoted.
  This rests on the `SetPause` doc comment and no test or code read of mine confirms it.

## Disputed

## Deferred

## Rulings
