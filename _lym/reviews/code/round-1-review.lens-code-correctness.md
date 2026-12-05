```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch the diff adds or changes through a concrete case.

**Cases run**

- **`tickCompacting`, the `/compact` typed this tick (outcome `CreelInjected`) with a later turn end in the same tick.** `CompactSendingAt` is set from `outcome.SendingAt` and saved. `turnEndAfterSending` finds the turn end (its second is after the sending second), so the abort fires. Correct.
- **`tickCompacting`, the outcome is unconfirmed.** `SendingAt` is the newest sending entry (`internal/orchcli/creelseam.go:146`), so it is never zero once the inject has been typed. Correct.
- **`tickCompacting`, a turn end in the same second as the sending record.** The test `At.Unix() &gt; sendingAt.Unix()` (`watcher.go:787`) rejects it, and the phase falls through to the timeout. Correct; the late exit is deliberate.
- **`tickCompacting`, the note turn's Stop is read after the phase starts but before the `/compact` is typed.** Creel types only into an idle pane, so that Stop's `At` is no later than the newest sending record. It does not count. Correct.
- **`tickCompacting`, a healthy compact whose boundary is followed by a turn end.** The boundary is searched first, and `qualifying` completes the phase before the turn-end exit is checked. Correct.
- **`tickCompacting` with `CompactSendingAt` zero (an adopted pending, or creel journaled no sending entry).** `turnEndAfterSending` returns false (`watcher.go:783`) and only the timeout applies. Correct.
- **`tickCompacting` when the watcher restarts after the typed save.** `initCursor` rewinds to `PhaseEventsOffset` and rebuilds `w.seen`, and `CompactSendingAt` is persisted. The abort still fires. Correct.
- **`abort` when `ContextTokens` fails.** The error returns, and the phase, `PhaseInjected` and `CompactSendingAt` stay saved. The next tick retries. Correct, with one wrinkle: while that read keeps failing, the turn-end branch returns before the timeout branch is reached. The timeout's own read of `ReadingTurnEnd` would fail the same way, so this changes nothing in practice. No finding.
- **`abort` → `toIdle` when the release fails.** `creelFailed` saves the idle state, then `toIdle` saves again. `LastDeferral` and `RestAfterAbort` are kept. Correct.
- **`enter`, the cycle start in `tickIdle`, and `ResetForFreshLaunch`.** Each clears both new fields. `startAutoReload` → `startReload` → `enter` (`watcher.go:1279`) clears them too. Correct.
- **`tickIdle`:**
  - `newest` nil, `RestAfterAbort` false, a request pending: no trigger, as before. Correct.
  - `newest` nil, `RestAfterAbort` true, a request pending, hard cap over and held: requested starts with quiet 0. `*w.newest` is never dereferenced because the requested trigger skips the reading re-read. Correct, no nil dereference.
  - `newest` nil, `RestAfterAbort` true, hard cap over, no request: no trigger, as before. Correct.
  - `newest` is a turn end, hard cap over, hold not active: hard fires after the idle grace, as before. Correct.
  - `newest` is a turn end, hard cap over and held, a request pending: requested starts. This is the intended change. Correct.
  - Held hard cap in clear mode: `hardHeld` is false and hard fires, as before. Correct.
  - Soft trigger: needs a turn end and no active deferral, as before. Correct.
  - Hard or soft trigger while the newest event is not a turn end: no trigger, as before. Correct.
  - `saveCycleStart` returns `errMarkerChanged`: nothing is saved, the hold is released and `RestAfterAbort` stays on disk. Correct.
- **`RestAfterAbort` with the watcher restarted while idle.** The cursor rewinds to `LastInjectionOffset` and events read since are read again, so `newest` is set before `tickIdle` runs. Correct.

**Findings**

1. **LOW, consistency.** `internal/orchengine/watcher_compact.go:613-614` (the timeout abort) together with `state.go:134-135` and `doc.go:122-123`.
   - **Summary:** the timeout abort sets `RestAfterAbort`, and the doc text says that means "the session then rests with no turn running". At the handoff timeout there is no evidence of that. A slow but healthy compact may still be running, or the operator may be in a turn after an interrupt. A pending request then starts mid-turn, guarded only by creel's idle check.
   - **Effect:** small. The note request is mail. A boundary from that compact landing later is still caught by the queued-compact withdraw or the idle detection of a compaction that happened on its own. The claim in the comment is still false for the timeout path.
   - **Evidence:** `watcher_compact.go:571` sets `RestAfterAbort` for both reasons; `watcher.go:979` reads it.
   - **Fix:** state the guarantee as "no turn end is awaited; creel's idle check guards the pane", or set the mark only on the turn-end abort.

No other defects found.

**Tool calls**

1. A grep for `SendingAt` producers and the reload entry paths. My context lacked the creel adapter that fills `SendingAt`, and whether `startAutoReload` clears the new fields through `enter`.
2. A read of `internal/orchcli/creelseam.go:125-169`, to confirm `SendingAt` survives into the injected and unconfirmed outcomes.

I created no throwaway repositories.
