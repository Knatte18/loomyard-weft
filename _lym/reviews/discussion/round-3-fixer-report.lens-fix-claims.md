```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens. I checked that each claim the fix added or rewrote holds against the code at HEAD.

Claims checked and found to hold:
- **Tackler order:** the tackler writes its attempt first, at `internal/sheddriver/tackler.go:235` before `:250`. Its budget counts every attempt (`len(attempts)`, `:205`), so "spends none of the run's tackler spawns" holds. Its prompt paths come from `dir` alone (`:247-248`). The order after the render (record, prompt, spawn, strand recorded) matches `:254-264`.
- **Batten hand-over seam:** batten's `driverDepsFor` sets no `HandOver` (`internal/battencli/drive.go:276-387`). A nil seam never hands over (`internal/sheddriver/drive.go:161`).
- **Run states:** `runStateBlocked` and `runStateFailed` exist (`internal/dobbyengine/passes.go:27-28`). The chase read only driven running runs (`severe.go:182,193`).
- **Driver lock:** `RunView.DriverLockHeld` reads `shedrun.DriverLock(prime, slug)` (`internal/battencli/dobbyreads.go:349`).
- **Pause behaviour:** `liftStall` keeps a chased stall held and counts an unchased one from the lift (`severe.go:302-306`).
- **D15's checkpoint:** remove, set-status, set-deps, merge, rename, prune and import all go through `boardCriticalSection`, which runs `checkTaskCreation` at `board.go:191`. That makes it a sound point to judge the allowlist.
- **`writePushed`:** only `loomcli/landingdeps.go:278`, `runpusher/parentseams.go:222` and `loomcli/aheadwiring.go:83` call it, so no board verb reaches it today.
- **Name trust:** "the guard trusts the strand name" matches `internal/boardengine/doc.go:281`.

Findings:

- **LOW**, D5, the added sentence "its driver stamps the halt facts on the prime's stop record".
  The wording is loose. `RecordHalt` writes the facts on the halt entry in the run's status history (`internal/sheddriver/drive.go:180-182`; `internal/battencli/drive.go:378-381`). The stop record names that entry through `HistoryIndex`, or holds the facts only when it names none (`dobbynotice.go:180-186`). D5's next sentence reads the facts "as `childHalt` reads the pair's", which is correct, so nothing ships wrong. A more exact wording: "stamps the halt facts on its status and stop record in the prime".

Tool calls:
1. Grepped `internal/boardengine` for the critical-section callers (Rename, Prune, ImportIssue, writeReportingSiblings). My context did not show whether those verbs pass the `checkTaskCreation` point.
2. Grepped `battencli` for where batten's location is set, and `sheddriver/drive.go` for `RecordHalt` and `StopRecord`. My context lacked where batten writes its halt facts.
