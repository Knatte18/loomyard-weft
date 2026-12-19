```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checking that the fix change set agrees with its callers, twins and docs.

Sets left unchecked:
- **F2:** I checked `taskWorktreePresent`'s callers only through the `readopt.go`, `cancelcmd.go` and `wire.go` sites. I did not open its callers in `dobbynotice`, `dobbywire`, `teardownpush`, `owner.go`, `drive.go` or `startguard.go`.
- **F4:** I did not check the `NamedWorktree` callers outside the dobby-path family one by one for writes.

Findings:

1. **MEDIUM**: `taskWorktreeComplete` in `internal/battencli/wire.go`. The half-pair case was fixed there, but `taskWorktreePresent`, which it sits on, still reads such a pair as absent.
   - `taskWorktreePresent` returns false on any `ResolveWorktree` error, which now includes `ErrRecordsSiblingMissing`.
   - `presentTaskWorktreePath` then refuses with "the task worktree for %q is not present at %s; … on another machine or was removed by hand; way forward: run `lym batten run`", although the directory stands and needs `lym fabric remove --force`.
   - The re-adoption `Gone` seam (`readopt.go`) now answers true for such a pair and goes on to Reconcile, Prune and Add.
   - The same pair therefore reads as "present, incomplete" through one function and "gone" through every other caller.

2. **LOW**: `Teardown.taskLocation` in `internal/pairteardown/teardown.go` switched to `ResolveForCleanup`, but its twin was left as it was.
   - The `taskLocation` closure in `hubRunReader` (`internal/pairteardown/runread.go:142-144`) still calls `ResolveWorktree`.
   - Its `pairHere` swallows the error as `err == nil`, so a standing half-made pair reads as not on this machine. `childHere` and `parkedHere` return the error.

3. **LOW**: `_lym/landing/summary.md`, "Listing, orphan and teardown code resolve it through `ResolveForCleanup`".
   - `CodeWorktrees` and `PairCompleteAt`, the listing and completeness code, do not use it. They skip the pair or report it incomplete from the error.
   - Only the orphan-pair listing, the bench-pair loop and `taskLocation` use it.

No throwaway repositories created.

Tool calls:
1. Read the `taskWorktreePresent` callers in `readopt.go`, `cancelcmd.go` and `wire.go`; my context had only their line numbers.
2. Read the worktree walks in `hubworkspace.go` and `worktreelist.go` and grepped other resolver sites; my context lacked their bodies. No finding from these.
3. Grepped the dobby-path function callers; my context lacked them.
4. Read the triage-path callers in `boardcli` and `retrocli`, to see how they take the new refusal. No finding.
5. Grepped the `DobbyGeometry` consumers; my context lacked them. No finding.
