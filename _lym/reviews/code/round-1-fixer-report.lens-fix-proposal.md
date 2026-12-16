```yaml
lens: fix-proposal
outcome: reported
```

no findings

I challenged each applied proposal and found nothing that breaks.

- **F1:** `HomeStateSubdir` is slash-separated, and `filepath.Join` normalizes it. The path is used only on non-Windows. The `{hubkey}` placeholder is substituted by the single-pass `strings.NewReplacer`, so it cannot collide with another placeholder. The new reflection test asserts the tag against `HubPathKey`.
- **F2:** The new loop is `$wait=5; do { …; if ($code -ne 0) { Start-Sleep $wait; $wait=$wait*2; if ($wait -gt 60) { $wait=60 } } } while ($code -ne 0)`. It uses no comma, `&gt;` or `%`, so cmd's parsing of the `cmd /c` line cannot break it, and the single-quoted PowerShell string keeps `$wait` from expanding early.
  - The reviewer's "reset to 5" is moot in this loop, because it ends on exit 0. Omitting it changes nothing.
  - `daemonwakeups_test` is a Go AST scan of the declared files, so a PowerShell string in `farmssh.go` does not trip it.
- **F4, F6, F9:** These are text changes. `lymdirs.FarmStatusRecordName` exists (`internal/lymdirs/dirs.go:560`), and the description validator accepted `one-way`.
- **F5:** `readFarm` has no caller other than `farmOf`, and no test compares its error-path result to a zero value. `checkMachine` in `internal/hubview/actions.go` ignores the facts when `ReadFarm` errors. `farm.html` renders the peers after the cause line, so the error page lists them.
- **F8:** Doc wording only.

Tool calls: one `grep` over `internal/` for other callers of `readFarm` and for `FarmStatusRecordName`, because my context held neither. No throwaway repositories were created.
