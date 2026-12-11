```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I checked what calls, reads or asserts it, and whether the diff leaves that wrong.

**Changes and their affected sets**
1. `EndSessionByName` signature gains `serverLockDir` (`overlay.go:305`).
   - Its one production caller, `pairteardown/reedsession.go:102`, is updated. Covered.
   - Its doc comment is updated, but one line is now wrong (F1).
   - `doc.go:175` "Engine-less functions" still holds: it reads no reed state, only a hub lock file. Covered.
2. `endSessionByNameVia` signature gains `scanSocket` and `serverLockDir`.
   - `endsession_test.go:25` and `:74`, and `endsession_integration_test.go:34`, are updated. Covered.
3. The listing rule moves into `noReedSessionLeftLocked`.
   - Its callers are `endSessionAndEmptyServerLocked`, `endServerWithoutReedSessionLocked` and `endSessionByNameVia`. Each runs under the server lock: Down at `lifecycle.go:913`, the boot at `lifecycle.go:385`, which spans `guardBootSessionLocked` at `:582`, and the overlay path itself. Covered.
   - The Down table in `lifecycleplan_test.go` still asserts the same rows. Covered.
4. `acquireServerLock` now delegates to `acquireServerLockIn`.
   - The boot and Down callers are unchanged.
   - `acquireServerLock`'s doc comment still lists only the boot and Down as holders (F2).
5. `serverLockHeld(t, e)` becomes `serverLockHeld(t, dir)`.
   - All callers are updated: `serverlock_test.go:43`, `lifecycleplan_test.go:80` and `endsession_test.go`. Covered.
6. The `serverProcesses` seam doc (`lock.go:56`) is reworded and now matches its use. Covered.
7. `endServerWithoutReedSessionLocked` adopts the rule. Its doc and the `tmuxconf_test.go` table are updated. Covered.
8. Docs describing the lock:
   - The `doc.go:44-48` paragraph is updated. Covered.
   - The `Geometry.LogsDir` doc (`geometry.go:41-43`) already says the lock orders boots "against a teardown that ends the server". Still correct.
   - No `pattern/` or `PATTERN.md` text names `EndSessionByName`, `reed-server.lock` or the server lock. Nothing is stale there.
   - The `pairteardown/doc.go` lines on ending the reed session are unaffected.
9. Rules and commits:
   - PATTERN-lym-files: the lock is taken through `internal/lock` under the hub's `.lym` logs directory. Compliant.
   - No declared PATTERN changes are rendered for this round, so "Declared PATTERN changes landed" has nothing to check.
   - The commit message carries a `Root-Cause:` trailer naming the defect: no lock and any failed listing counted as an empty server. It has no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: `serverLockHeld` changed signature without loosening.
   - No stencil is touched.

**Findings**
- **F1. LOW, consistency.** `internal/reedengine/overlay.go:304`: the `EndSessionByName` doc still says "An absent session returns (false, nil) and touches nothing".
  - Evidence: `endSessionByNameVia` now calls `acquireServerLockIn(serverLockDir)` before `hasSession` (`overlay.go:314-318`), and that call runs `os.MkdirAll(dir)` and creates `reed-server.lock` (`serverlock.go:33-38`).
  - So an absent session now creates the hub logs directory and the lock file, which the doc says it does not.
- **F2. LOW, consistency.** `internal/reedengine/serverlock.go:22-26`: the `acquireServerLock` doc names only "A session boot" and "Down" as holders of the hub-wide lock. It concludes only that no boot lands inside Down's check.
  - Evidence: the diff adds a third holder of the same lock file. `endSessionByNameVia` (`overlay.go:314`), through `acquireServerLockIn`, holds it from `has-session` through the server teardown.
  - The doc that defines the lock's holders no longer lists them all. The package doc at `doc.go:46` was updated; this one was not.

No throwaway repository was created.

Tool calls:
1. Grep of the repo's `.md`/`.go`/`.yaml` files and of `pattern/`, `PATTERN.md`, `docs/` and `pairteardown/doc.go` for `EndSessionByName`, `reed-server.lock` and server-lock wording. The manifest held no doc or rule search.
2. Read of the `geometry.go` `LogsDir` doc, plus greps of `PATTERN-lym-files.md`, `PATTERN-pair-remote.md` and `pairteardown/doc.go` for reed/server lines. Call 1 named these files, but the manifest lacked their text.
