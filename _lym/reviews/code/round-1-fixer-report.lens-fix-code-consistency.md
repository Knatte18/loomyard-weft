```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (lens fix-code-consistency).

Finding sets left unchecked: none. I reran the searches for F1, F2, F3, F4, F9 and F10. F5, F6 and F7 are single-site, and F8 is the parent's decision.

Findings:

1. **LOW**: in `pattern/PATTERN-daemon-wakeups.md` (the status-feed bullet, clause the fix rewrote), "a round spawns one `wsl.exe` that lists the running distributions" does not hold for either script.
   - `Send-Status` calls `Test-Running`, and `Update-DiscoveryPort` calls it again whenever `tailscale` names an address, so a round spawns two listing `wsl.exe`.
   - The fix now gives the farm's loop that second call too (`try{Send-Status}finally{Update-DiscoveryPort}` in `farmFeedMode`), while the added clause mentions only `tailscale`, `netsh` and `wsl.exe` "to check the discovery port".

2. **LOW**: the `farmHostScript` doc comment in `lymnet/peerengine/windowshost.go` still says "With `feed` it hands WSL the tailnet status each minute for as long as the farm window is open."
   - The `feed` mode now also keeps the discovery port pointed.
   - The fix updated this in `farmFeedMode`'s comment, `doc.go` and `docs/gate-farm.md`, but not here.

Everything else I checked agrees with the change:
- No other test writes an old revision expecting no feed. `start_test.go:387` uses `WindowsSetupRevision - 1` to test a lagging script, not the feed.
- No "registered the feed" or "scheduled task writes" wording remains.
- No "both ports" or "ten minutes" wait text for this script remains.
- The batch `rem` and `Ready` texts in `windowssetup.go` claim no window ordering.
- The remaining `Stop-Process` calls there end keeper and earlier-window processes, not feeds.

No throwaway repository was created.

Tool calls (5 of 6):
- grep for revision-minus and `statusFeed` uses in Go files: the parent had not searched other tests for the F1 premise.
- grep for scheduled-task and feed wording in `pattern`, `lymnet`, `internal` and docs: needed for the F9 and F10 sets.
- grep for old wait, ordering and kill wording: needed for the F2, F3 and F4 sets.
- read of `windowssetup.go` lines 30–71: the batch `rem` texts were not in context.
- grep for the `farm.ps1 on` step in `windowssetup.go` and feed wording in `PATTERN-gate-farm.md`: neither was in context.
