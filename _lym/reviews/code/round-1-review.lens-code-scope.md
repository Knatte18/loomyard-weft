```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the Goal points of the decision record, in the code-scope lens.

**Decisions.** The record holds no plan and no `Added after Discussion` entries, so the decisions are the three Goal points under `## Idea`:
- **G1:** Shuttle's check after the paste tells a queued command apart from one taken as a prompt.
- **G2:** On a queued command, the send waits for it to run, read through `CompactedSince` for a compact, instead of failing the delivery.
- **G3:** A resend of a session command first checks whether the earlier one took effect, so a compact, clear or skill load never runs twice.

**Per change:**
- **C1** traces to G1. It adds the `QueuedInputReader` interface (`engine.go`), Claude's `QueuedInput` with its needle and assertion line (`claudeengine/session.go`), and the claudeengine `doc.go` line.
- **C2** traces to G1 and part of G2. In `confirmPasted`, the `queued` flag and `commandQueued` (`send.go:774-783`, `sendsignals.go:77-92`) stop the send failing on a queued command.
- **C3** traces to G3. `pasteVerified` now saves a pending-send record on `ErrCommandTakenAsPrompt` (`send.go:633`), and `retryLanded` checks for a session start of the landing source when the send starts no turn (`send.go:739-745`).
- **C4** is forced by C2 and C3. The signal readers move into `sendsignals.go` and the ratchet entry drops to 1037 (`filelength_test.go`), since growing `send.go` would break PATTERN-file-length. The moved code is unchanged.
- **C5** is forced by C1–C3. These are the doc edits: `shuttleengine/doc.go`, the `ErrCommandTakenAsPrompt`, `pasteVerified`, `retryLanded` and `confirmPasted` doc comments, and the `creelcli/delivery.go` `mapDeliveryError` comment.
- **C6** is forced by C1–C3. These are the tests: `TestQueuedInput`, the new rows in `checkPastedSessionCommand` and `checkLandingStartConfirmation`, and the fake `slashPasteEngine.QueuedInput`.

**Per decision:**
- **G1:** built by C1 and C2.
- **G2:** partly built by C2. The send no longer fails, but it does not wait for the command to run, and `CompactedSince` is not used.
- **G3:**
  - Clear and compact are built by C3.
  - Skill load goes through `sendVerified` as a prompt (`session.go:60`), so the existing turn-start check in `retryLanded` already guards its resend. The change description's claim holds.
  - Reload-plugins and remote-control are not built.

**Findings**

1. MEDIUM, class `scope`, `internal/shuttleengine/send.go:774-817`. G2 asks that a queued command be waited for until it runs, read through `CompactedSince` for a compact. Once `queued` is set, `confirmPasted` returns nil as soon as the window closes with the box read empty (`send.go:809-811`), or at once on an empty box when no landing source applies (`send.go:795-796`). It never confirms that the queued command ran. `CompactedSince` is not used, and no ruling or `Pattern-Departure:` trailer licenses the departure. Only the writer's own change description gives a reason (`summary.md:26-27`). A compact queued behind a turn longer than the submit window confirms with nil before the compact has taken effect. Evidence: `send.go:795-811`, `decision-record.md:18`, `summary.md:26-27`.

2. LOW, class `scope`, `internal/shuttleengine/send.go:742-743`. G3 says a resend of any session command first checks whether the earlier one took effect. For remote-control and reload-plugins, `retryLanded` returns false (`landingStart == ""`) and the command is typed again. Remote-control has its own readable connection record (`remoteControlCheckpoint` and `awaitRemoteControl` at `session.go:497`, `session.go:516`), so its earlier effect could be read. The change description explains the gap (`summary.md:30-31`), but no ruling or trailer licenses it. Evidence: `send.go:742-743`, `session.go:469`, `session.go:497-516`.

No change in the diff traces to no decision.

Tool calls:
1. A grep of `Runner.LoadSkills` in `internal/shuttleengine/session.go`, to check whether a skill load goes through the prompt path for G3. My context did not hold the `LoadSkills` body.

No throwaway repositories were created.
