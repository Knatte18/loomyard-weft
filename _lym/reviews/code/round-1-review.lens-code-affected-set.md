```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **New field `State.ExitRelaunch` (`exit_relaunch`).**
   - Writers:
     - `relaunchStrand` (start.go:882) sets it from the note. Covered.
     - `adoptStrand` (start.go:1038) clears it. Covered.
     - `ResetForFreshLaunch` keeps it. Covered.
     - The watcher's `resetForOtherStrand` (watcher.go:819, 852) resets onto the same strand and keeps it. Covered.
     - `recordSessionID` (watcher.go:450–455) gives the strand a new session id and keeps the mark. **Not covered** (F1).
   - Readers: the watch closure (watch.go:322). Covered.
   - Docs: doc.go:274–276, restart.go:37 and the state.go field comment. Partly wrong (F1).
   - Fixtures and other packages: a grep for `exit_relaunch` finds no reader outside orchengine/orchcli and no JSON fixture. Nothing to update.
   - PATTERN-tolerant-records: the key is optional and older binaries decode it as false. Compliant.
2. **`ResetForFreshLaunch` survivors list (state.go:502–503).** The doc comment is updated and `TestResetForFreshLaunch` asserts the field survives. Covered.
3. **`launchNote.exitRelaunch` field.** Literal sites:
   - start.go:697 and start.go:770 pass false. Correct.
   - watch.go:203 and watch.go:217 pass true.
   - watch.go:323 passes the zero note.
   - Tests use `launchNote{text: …}` with the mark false.
   All covered.
4. **New `restartExitRelaunched`.** Callers: the watch closure and one test row. Its doc comment says "the resumed conversation already holds it". That claim is wrong for a session the strand got after a handoff cycle (F1).
5. **`relaunchStrand` and `adoptStrand` doc comments.** Updated. Covered.
6. **orchengine doc.go and the `OrchRestart` doc comment.** Updated to describe the mark. The only other doc that names the restart closures, `docs/research/no-fake-other-modules/mail-board.md:70`, says nothing about the note. Not stale.
7. **PATTERN and stencils.** The directive declares no PATTERN changes, the diff changes no stencil, and the exit-note stencil's wording is unchanged. Nothing to land.
8. **Commit message.** The single commit 6aab384d8 has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The message matches the diff, and no departure needs one. Whether a `Root-Cause:` trailer is owed is the handler's call, outside this lens.

**Findings**

- **F1 — MEDIUM, consistency.**
  - Location: `internal/orchengine/state.go:99-103`, also `internal/orchcli/watch.go:210`.
  - Summary: the `State.ExitRelaunch` comment says the mark is true when "the session Strand runs was launched with the exit note" and that "Every other launch or bind clears it". The `restartExitRelaunched` comment says a resume carries no note "since the resumed conversation already holds it". Neither holds once the orch's strand gets a new session in the same process through a handoff cycle, refresh or distill.
  - What happens: `recordSessionID` (watcher.go:450–455) swaps `SessionID` to the new session and leaves `ExitRelaunch` true. That session was never given the exit note. A later usage-limit or tenting resume through `restartExitRelaunched` therefore resumes a conversation without the note and adds none.
  - Evidence: `internal/orchengine/watcher.go:450-455` keeps the mark. renewOrchAccount's comment at start.go confirms that "A refresh or distill gives the same process a new session, which only the orch state records."
  - Fix: either clear `ExitRelaunch` where the session id changes in `recordSessionID`, or reword both comments to match what the code does.

**Tool calls**

1. Grepped for `exit_relaunch`, sibling JSON keys, and docs, stencils and PATTERN text that describe the exit relaunch, and read watcher.go:440–460 (`recordSessionID`). The manifest named lines 450–454 but my context did not hold their content or the docs search.
2. Grepped doc.go for its survivor and session-id descriptions and read the watcher reset's owner (`resetForOtherStrand`), to learn which path line 852 belongs to. The manifest held only the reset line, not its function.

I created no throwaway repositories.
