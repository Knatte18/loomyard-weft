```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that were applied.

Proposals challenged: F1, F2, F5, F6, F7, F8, F9, F10, F11. I built no case against F5, F6, F7, F9, F10 or F11.

1. **BLOCKING: F2's dirty-file deferral in `internal/hubreconcile/beamdefaults.go` (`moveBeamDefaultsToPrime`).** A move commit that fails after `git add` leaves lym's own staged change behind, and every later walk then defers on it.
   - `internal/gitrepo/gitrepo.go:141-160` (`StageAndCommit`) runs `git add` and then `git commit`, and does not unstage when the commit fails (a hook, a missing identity, signing).
   - `fail()` restores only the working file, so the index keeps the moved content.
   - On the next walk, `f.Status()` reports the path (staged differs from HEAD, or an added entry with the file deleted). The walk logs "uncommitted changes", returns `deferred`, and leaves the stamp stale for good. Before F2, the retry committed.
   - The operator's next commit in the prime records would also take in the staged value.
   - The `FailedCommit` test row misses this, because a held `index.lock` fails at `git add` and nothing gets staged.

2. **MEDIUM: F1's kept value and its way forward in `internal/dobbyengine/hubdefaults.go` (`MoveLine`, `Refused` case).** With two or more refused values in the board file, the named steps are refused for the first one.
   - `LoadConfig` reports the first bad per-task key in `TaskSettingKeys` order.
   - `lym config beam --set <first>=<value>` in the prime changes the load error from the first key's to the second's. `newLoadFailure` (`internal/configcli/configcli.go`) treats a different error as new and rolls the write back.
   - `lym config beam --layer default --unset <first>` fails the same way through `checkHubModule` and `newLoadFailure`.
   - The notice lists the keys in that order, so following it as written fails. Working from the last key back, or unsetting them all in one call, would pass.

3. **LOW: F8's kept envsource marker, in `MoveLine` and the `TestMoveHubDefaultsToPrime` marker row.** A marker that expands to a valid value (`${WATCH}` set to `rows`) worked under the old lookup. The notice now says "${WATCH} is not a value the key takes", which is false for the expanded value. The real reason, that a marker is not moved because its expansion belongs to one machine, is only in a code comment.

Further tool calls:
1. One grep: read `StageAndCommit` (whether a failed commit unstages) and `notifyReinterpretations` (the notice wording). My context held neither body. The notice wording yielded no finding.
