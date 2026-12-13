```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (`QueuedInput`, `commandQueued`, the `queued` branches in `confirmPasted`, the new tests and the changed doc claims).

1. **MEDIUM**, `internal/shuttleengine/run.go`, `typeVerified` doc: "A send left in the box or taken as a prompt is recorded as pending; its retry types nothing once it took effect."
   - The claim is false for a command with no landing source (reload-plugins, remote-control).
   - `retryLanded` returns `sc.landingStart != "" && sessionStartedSince(...)` for every `startsNoTurn` send, so it always types these again, whether or not they took effect. That is the gap F8 leaves open.
   - The `PATTERN-reed-panes.md` bullet written in the same round does say "for a command that has one (clear, compact)".

2. **LOW**, `internal/shuttleengine/send.go`, `confirmPasted`: the new `case queued:`.
   - It sits above the `box == normalized || OwnPastePlaceholder` case, so once `queued` is set, a box holding exactly the sent text gets no Enter. The review's fix skipped only the two error cases.
   - The doc comment still says without qualification that such a box "means the Enter did not take: an Enter is sent, unless an operator is active".
   - The new sentence, "no later turn start, box reading or window close fails the send", does not say the Enter is dropped.
   - The fixer-report should also name the dropped Enter as a departure from the proposed fix.

I found no other wrong results or broken callers:
- **Signature change:** `QueuedInput` has one caller and two implementers, and all are updated.
- **Restores:** the red-check breaks are all out. The final diff was only the test fake, and the gate passed on the restored tree.
- **Tests:** the two new false rows and the new box row were seen failing with their code broken.

One point is unverified and not raised as a finding: `QueuedInput` returns false if another queued message is drawn between our command and the hint, or if Claude Code shows the queued command as a `[Pasted text #n]` placeholder. The one live capture shows neither case.

Extra tool calls: none.
