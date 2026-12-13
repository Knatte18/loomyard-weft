```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed behaviour, I list what reads or describes it and whether the diff leaves it right.

**Affected set per change**

1. **`pasteVerified` now also keeps a pending-send record on `ErrCommandTakenAsPrompt`.**
   - Readers: `retryLanded` (send.go:723) is covered. `run.go:1090` clears the record before the pending prompt goes out; it is unaffected.
   - Docs:
     - `pasteVerified`'s doc, send.go:610: updated, covered.
     - `pendingSend`'s type doc, rundir.go:301-303: not updated (F2).
     - `typeVerified`'s doc, run.go:1732: not updated (F3).
     - PATTERN-reed-panes background, pattern/PATTERN-reed-panes.md:76-79: not updated (F1).
   - Test: the `wantPending` row in session_test.go is covered.
2. **`retryLanded` treats a no-turn command as landed when a session start of its landing source lies past the offset.**
   - Caller: `sendVerified`, run.go:1688. Its doc at run.go:1675 is generic and still right.
   - Docs:
     - `retryLanded`'s doc: covered.
     - shuttleengine/doc.go:366: covered.
     - creelcli/delivery.go:539-540: covered.
     - creelcli/doc.go:101-103 says nothing on commands, so it is not stale.
     - PATTERN-reed-panes.md:77-79 says "otherwise the send types as usual", which is now wrong (F1).
     - run.go:1732 (F3).
   - Test: the new `checkLandingStartConfirmation` row is covered.
3. **`confirmPasted` no longer fails when the command shows queued; new `commandQueued` and `QueuedInputReader`.**
   - Docs:
     - `confirmPasted` doc: covered.
     - `ErrCommandTakenAsPrompt` doc: covered.
     - shuttleengine/doc.go:365: covered.
     - claudeengine/doc.go:516: covered.
   - Engines:
     - Claude implements it, with a compile-time assertion at session.go:29.
     - Codex and `shuttlefake.Engine` (shuttlefake.go:72-73) do not. The capability is optional, so that is no finding.
   - Creel mapping test: creelcli/delivery_test.go:534-544 still passes `ErrCommandTakenAsPrompt` through, and the mapping is unchanged, so it is covered.
   - PATTERN-shuttle-provider-seam: the Claude hint lives only under `claudeengine`, and `shuttleengine` imports no engine. It holds.
4. **Signal readers moved to `sendsignals.go`.**
   - Callers: run.go:1078 for `promptTurnStartedSince`; send.go for the rest. Same package, nothing to update.
   - The new file is 94 lines, under the cap.
5. **File-length ratchet entry for send.go set to 1037.**
   - `wc -l` gives 1037. PATTERN-file-length holds.
6. **Commit message.**
   - It carries a `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:` trailer.
   - No declared PATTERN changes exist to check.

**Findings**

- **F1, MEDIUM, consistency.** `pattern/PATTERN-reed-panes.md:76-79` is left stale by the diff.
  - The rule says a pending-send record is kept by "A send that may leave its text in the box". It also says the next send types nothing only when the same text has "a turn start past the offset", and "otherwise the send types as usual".
  - After the diff, two things hold that the rule does not say:
    - a command taken as a prompt also records, though its text left the box (send.go:633);
    - a no-turn command with a landing source types nothing on a session start of that source past the offset, and never on a turn start (send.go:742-744).
  - The repository's rule document now contradicts the code.
  - Fix: update the bullet to state both cases.
- **F2, LOW, consistency.** `internal/shuttleengine/rundir.go:301-303`, the `pendingSend` doc, is stale.
  - It still says the record is "a send that may have left its text in the strand's input box", and that "a later turn start past it reads as the text going out".
  - The diff makes it also record a command taken as a prompt, read through a session start of the landing source (send.go:633, 742-744).
- **F3, LOW, consistency.** `internal/shuttleengine/run.go:1732`, the `typeVerified` doc, is stale.
  - It says "A paste that may have left its text in the box is recorded … and the retry of the same text types nothing when a turn has started since".
  - It does not mention the command-taken-as-prompt record, nor the session-start reading that now decides a command's retry (send.go:742-744). For a command, a turn start no longer makes the retry type nothing.

No throwaway repositories created.

Tool calls:
1. Grep across the repository for the capability readers, `ErrCommandTakenAsPrompt` and as-a-prompt wording, and pending-send docs: the manifest did not cover docs, rule files or tests outside the read spans.
2. Read PATTERN-reed-panes.md 68-90, creelcli/delivery_test.go 520-560, creelcli/doc.go 95-110 and the shuttlefake capability assertions: the first grep found these as members of the affected set, and the manifest had not read them.
