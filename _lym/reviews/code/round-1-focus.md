---
round: 1
focus:
  - "internal/orchengine/watcher.go tick: a failed save now makes the next tick read the same events again. Trace every effect the first pass had before the save (w.newest and w.newestRead, w.compactedAt, w.seen, the ContextTokens, UsageLimit and CompactedSince reads, the logs) and settle whether running each a second time is correct."
  - "internal/orchengine/watcher.go tick with restart.go restartOnTurnEnd: SwitchAccountOnLimit and RefusedResume run before the save. Settle, from their production implementations, what a second call for the same turn end answers and records, and whether a restart or a usage limit can be lost or doubled when the first pass's save failed."
  - "internal/orchengine/restart.go restartOnTurnEnd, every path that returns restarted=true (failed restart, dropped restart with the same strand, followed restart): the cursor is no longer moved on these paths. Settle what the next tick does on each, and whether the changed comment above the call in watcher.go states what is and is not kept."
  - "internal/orchengine/watcher.go tick: check that every path on which the state built from the events can fail to persist leaves the cursor unmoved, including saves made before or after the readingChanged save, and that the rewritten comment on the memory commit is true of the code below it."
  - "internal/orchengine/watcher_usagelimit_test.go TestWatcher_UsageLimitSurvivesAFailedSaveOfTheTickThatReadIt: settle which call in the failing tick returns the error (an earlier save would leave the events unread regardless of the fix), and so whether the test fails without the change."
---

Seed focus for a two-file bug fix measured against the decision record's goal: move the watcher's events cursor only after the state save succeeds.
The entries ask what moving that assignment changes on the retry and early-return paths, and whether the new test reaches the changed line.
