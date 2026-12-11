```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1/F2 change set against its surroundings and covered sets.

Unchecked sets: none. I reran the F1 search for docs, callers and tests of the listing rule and `EndedServer`. I reran the F2 search for references to the renamed test.

**MEDIUM: the change description still states the old listing rule and the old test names**
- Concerns: `_lym/landing/summary.md`. The fix changed the rule, and this file was not updated.
- Lines 17-18 say: "A listing error ends the server only when `IsNoServer` holds … Any other listing error is logged at Warn and leaves the server up."
  - `serverlock.go` now ends the server on any failed listing when no process holds the socket.
- Line 31 says "`IsNoServer` already tells that case apart from a failure on a live server."
  - F1 shows that claim is false.
- The Tests section names the row `ListingFails` and the test `TestEnsureServerAndSession_HoldsTheServerLockWhileItChecksForItsSession`.
  - Both were renamed, to `ListingFailsWithAProcessOnTheSocket` and `…FromItsSessionCheckThroughItsSpawn`.
  - It doesn't mention the new `ServerExitsDuringTheListing` row or the new `new-session` assertion.
- Evidence: summary.md:17-18, 30-31, 39-43, set against serverlock.go's new branch and lifecycleplan_test.go:58-60.

**MEDIUM: a failed process-table scan now counts as "socket free", but the scan's own doc says nil means the read failed**
- Concerns: the new branch in `endSessionAndEmptyServerLocked`, `if pids := scanSocket(); len(pids) &gt; 0 { … leave up }`.
- `proctree_windows.go:77` says "Returns nil on query failure; callers degrade to best-effort behavior". `proctree_linux.go:108` says "Returns nil on read failure."
- The new caller reads that nil as no process on the socket and runs kill-server. So a failed listing together with a failed scan (for example, the PowerShell CIM query failing) ends a server that may host sibling sessions.
- This contradicts the function's own doc ("the server may still host sibling worktrees' sessions") and the change's stated goal (summary.md:6).
- Evidence: proctree_windows.go:87-90 (`if err != nil { return nil }`) and serverlock.go's new branch.

Checked and consistent:
- `DownResult.EndedServer` (lifecycle.go:63-65), doc.go:46-47, the test doc at lifecycleplan_test.go:33-34, and serverlock.go's comments all state the new rule.
- doc.go:270-271 ("trusts no CLI exit code as a death signal") now agrees with the code.
- `reedcli/up.go:143` still reads `EndedServer` as "Down wrote the stop", and that holds because every `ended=true` path calls `writeDiscoverStop`.
- No other test references the old test name or the old row name.
- The `serverProcesses` seam is used only in `endSessionAndEmptyServerLocked`. `ensureServerGoneLocked` and `sessionlessSocketHolderPersists` still call the real scan, which is consistent because that seam is documented as covering only Down's listing decision.

I created no throwaway repositories.

Tool calls:
1. grep of the repo for listing-rule wording, `EndedServer` and the old test and row names, plus doc.go:265-275. Needed to rerun F1's and F2's set searches beyond the files in my context.
2. up.go:135-150, a grep of summary.md, and a grep for seam users. Needed to check the `EndedServer` caller and the change description, which weren't in my context.
3. summary.md:20-45. Needed the full stale passages to cite them.
