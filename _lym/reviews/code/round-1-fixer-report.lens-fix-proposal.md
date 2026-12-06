```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind F1, F2 and F3 as the fixer carried them out.

**LOW — F2 stops the strand even when no verdict landed**
- Changed text: `attachAndConclude` and `concludeWait`'s not-found branches now call `stopAndConclude` unconditionally (`tackler.go:198-200` and `:332-334`). The `TestTacklerCall_Rerun` row "attempt with no live run and no verdict reads hand-back missing" now expects `wantStopped: ["old-guid"]`.
- The finding's premise is a verdict that lands in the gap before the attach. The change also stops the strand when there is no verdict, which only hands back `missing`.
- Evidence:
  - `AttachIfLive` returns not-found for a candidate that is not attachable. `strandRemovable` (`internal/shuttleengine/stop.go`) removes a strand that is `Held` for a relaunch, or own-window and present, whatever its live state. So a held tackler with no verdict is now killed where it was previously left alone.
  - `stopAndConclude`'s doc says "A tackler that wrote its verdict has no work left". On this path no verdict is guaranteed.
- Fix that holds without the broader behaviour: stop only when `ReadTacklerVerdict` finds a verdict, otherwise call `c.conclude` as before. The not-found no-verdict row would then keep its `wantStopped` empty.
- Otherwise F2 holds. `StopStrand("")` returns nil: `FindRun` errors on an unknown guid, then `removeStrandIfPresent` finds no tracked strand. A failed stop only logs a Warn.

**F1 and F3: no findings.**
- F1: the marker is used only when `markerErr == nil`, `markerFound`, `marker.Attempt == attempt.Number` and the guid is non-empty. Every other case falls back to `attempt.StrandGUID`, so a verdict on disk still concludes. A marker owned by this attempt names the strand a later attach actually ran, so preferring it is consistent with the rest of `settleExisting`.
- F3: the count `runStops + len(stoppedGUIDs) == wantStarts` holds on every `SpawnPath` row. Start-error and refusal rows start none and stop none. Each started row ends once, through `run.Stop` or `StopStrand`. No row exists where a correct double stop is expected.

Tool calls:
1. Read `internal/shuttleengine/stop.go` (lines 150-175, 250-290) and `internal/shuttleengine/attach.go` (lines 170-215), to confirm `StopStrand("")` behaviour, what `strandRemovable` removes, and what makes `AttachIfLive` return not-found. My context held only the reviewer's line citations, not the code.

No throwaway repository created.
