```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens on the change set. Findings:

1. **MEDIUM** — `internal/shuttleengine/claudeengine/doc.go:405` says "An opened session outside a hub writes no settings and gets no scope."
   - `OpenLaunch` (`command.go`, F11 fix) now gives that session an inline `--settings` JSON holding the status line.
   - The sentence is right about files and scope, but a reader would take it to mean the session has no settings at all.
   - `doc.go:172` and the `OpenLaunch` doc say every session gets lym's status line.
   - Suggested fix: add "beyond the inline status line settings" to the doc.go sentence.

2. **LOW** — `doc.go:172` says "The entry holds its account, hub, kind, model and last activity, which never moves back."
   - F8 added `StampedAt` to `ledgerEntry`, and that sentence omits it. `summary.md` was updated for the same field.

3. **LOW** — `sessionledger.go:28` says `ledgerPruneAge` is "the age past which a ledger entry's last activity, or a sample's time, is pruned".
   - Pruning now uses `lastSeen()`, the later of last activity and `StampedAt`, so the constant's doc is stale.
   - The `recordLaunch` doc was updated and says "last activity and newest call".

No further inconsistencies found.
- Nothing else still names `readUsage` or `hubAccountDirs`.
- `buildOpenCmd`'s parameter rename and doc agree.
- `statusLineRefreshSeconds` as a constant still fits its use in `settings.go`.

Tool calls: one `grep` across `docs`, `internal/shuttleengine`, `claudecli`, `lymdirs` and `pattern` for stale references, because my context holds none of the package docs (`doc.go`) or the other docs. No throwaway repositories were created.
