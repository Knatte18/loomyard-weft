```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F8 and F9 proposals as the fixer carried them out.

**LOW** — `accountenv.go` `launchConfigDir`, new lines `candidates, _ := letters.hubCandidates(accounts)` and `c.refreshStaleReadings(candidates)`.
- **Summary:** the refresh now runs for every setting, but only an `auto` pick used to take it.
- **Evidence:**
  - Before the fix, `launchConfigDir` reached `judgeAccounts` only through `decideRow`, `resolveSetting` and `pickRow`, and only when the choice was `auto`.
  - `resolveSetting` returns early for a fixed letter, and `reservedRow` also skips `pickRow`.
  - The new refresh sits before `decideRow`, so a worktree on a fixed letter now sends up to one usage request per stale hub account (each up to five seconds) and writes the cache records. None of that was needed to decide its config directory.
  - The doc comment on `launchConfigDir` still says it decides the row "without writing".
  - The sole caller is `resume.go:74`.
- **Fix:** guard the refresh to the `auto` case, or leave it out and accept that this read-only path judges from stored readings. The review's own `fix` text asked for the unconditional refresh, so this is a flaw in the proposal, not the fixer's slip.

**F8, other checks (no findings):**
- `pickRow` has two callers, `writeSettledRow` and `launchConfigDir`, and both refresh the same `hubCandidates` set before it runs. The `decideRow` grep found no third caller.
- The other `judgeAccounts` callers keep their refresh.
- The comment "so no request runs there" holds: under the lock, `decideRow` reaches only `reservedRow`, which reads `accountUsage`, and `judgeStoredAccounts`. Neither takes a reading.

**F9 (no findings):** the new doc comment is a comment only. `tiergate.Require(t, 3)` is unchanged, so no behaviour moved.

Tool calls:
1. `grep -rn "launchConfigDir()"` over `internal` (non-test files), to find the callers of `launchConfigDir`; my context held only its body.

No throwaway repositories created.
