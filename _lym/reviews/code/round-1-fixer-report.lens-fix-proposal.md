```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge, through the proposal lens, the reviewer's proposals the fixer carried out as proposed (F2–F13 except F1).

Findings:

1. **MEDIUM — F11, inline `--settings` JSON on a pwsh pane line.**
   - Changed text: `OpenLaunch` in `command.go` now does `settingsPath = string(inlineSettings)`, and `buildOpenCmd` runs it through `sh.Quote`.
   - Where it breaks: `pwshShell.Quote` (`internal/shell/pwsh.go:12`) only wraps in single quotes and doubles `'`. The JSON holds `"` and `'`, for example `{"statusLine":{"command":"'/x/lym' claude statusline ..."`.
   - Concrete case: on Windows, pwsh passes an embedded `"` to a native `claude` process with the quotes stripped, which is a known pwsh behaviour I did not test. Claude Code would then get invalid `--settings` JSON.
   - The fixer's no-board test only checks a POSIX-shaped prefix, so it cannot catch this.
   - The operator path (`operatorStatusLineArgs`) avoids it by passing argv directly rather than through a shell line.
   - The reviewer offered a settings file under `dir` as the alternative, which this line cannot break.

2. **MEDIUM — F11, a no-board open now refuses when the lym binary does not resolve.**
   - Changed text: `OpenLaunch` hoists `LymBinary()` out of the board branch and returns `resolve the lym binary the status line runs: %w`.
   - Before the fix, a no-board open never called `LymBinary`, so it launched.
   - The sibling operator path warns and continues without the status line when the binary does not resolve.
   - The change description's design decision says refusing a session over a missing reading costs more than the gap.
   - This fix makes the same gap refuse the open, which contradicts that sibling decision.

3. **LOW — F4, `minimumActiveTime` is an unused unexported constant.**
   - Changed text: `sessionledger.go`, the const block.
   - Nothing reads it, so a staticcheck/`unused` pass (U1000) would flag it. I could not confirm the repository runs one.
   - Its doc invents semantics ("a pacing forecast counts its account's rate") that no code in this change backs.

4. **LOW — F8, pruning of ledger entries an older build wrote.**
   - Changed text: `lastSeen` and the `maps.DeleteFunc` prune in `recordLaunch`.
   - An entry with zero `LastActivity` and no `StampedAt` still has `lastSeen()` equal to the zero time.
   - Any other launch's call prunes it at once, which is the original premise of F8 for such entries.
   - Entries written after this change always carry `StampedAt`, so the case only arises for an existing ledger.

5. **LOW — F6, the expected record is derived from the test's own table.**
   - Changed text: `accountmigrate_test.go`, the `want` built by `slices.Contains(tt.wantRegistered, 2)`.
   - It hard-codes `Windows: map[string]usageWindow{}` (non-nil empty). That passes only because `mergeUsage` allocates a map, so the assertion couples to that implementation detail rather than to "nothing seeded".

No findings on F2, F3, F5, F7, F9, F10, F12 or F13.
- F7's lock order is safe: the ledger lock is taken first, then the usage file's shared lock, and `writeUsage` takes only the usage lock.
- F12's constant expression is valid.

Throwaway repositories created: none.

Tool calls:
1. `grep` of `internal/shell/*.go` for `Quote`, because my context had no shell-quoting code and F11 depends on pwsh quoting.
