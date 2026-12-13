```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set, covering sibling docs, callers and each finding's set.

Sets left unchecked: none. F3 is the parent's decision and was not in scope.

- **LOW**: `pattern/PATTERN-gitrepo-client-boundary.md`, background of `## Repository programs` (the "What -c cannot reach" bullet). The fix added "on Linux and outside a go test binary" to the Rule line (F9), but the background still says that while a `git_check` start is registered "every git child runs under `lym tenter freeze`". Its only exceptions are the three spawns, plus "A process inside a tent runs git itself". The off-Linux and go-test direct runs are missing from this copy of the rule. `gitCommandLine` in `internal/gitexec/freeze.go` runs git directly in both cases, and `doc.go` says so.
- **LOW**: `_lym/landing/summary.md`, `## What changes`. The description was not updated for behaviour this round added. Under the verb, the stall bound now runs from git's start (reported by an added `GIT_TRACE` file), and an EAGAIN start refusal is now retried. The change also lists a new unbounded-wait loop in `pattern/PATTERN-daemon-wakeups.md` and `cmd/lym/daemonwakeups_test.go`, while the **Docs** bullet names only `gitexec`'s doc and the client boundary pattern.

No caller or sibling disagreement turned up for F1, F5, F6, F7 or F8:
- `internal/fabricengine/destroy.go:2063` is the only `ExitCode == -1` reader of a git error that the search found, and F7 leaves it as is by design.
- No file outside `gitexec` refers to the trace file names or to `FreezeRefusedError` causes, other than the `PATTERN` text above.

Tool calls, none of which created a throwaway repository:
- `git grep` for freeze-verb and `FreezeRefused` mentions outside `gitexec`: my context did not show repo-wide twins of the refusal and freeze text.
- `git grep` for `GIT_TRACE`, packet trace and stall bound outside `gitexec`: my context did not show outside dependants of the F2 change.
- `git grep` for exit-status and EAGAIN consumers: my context showed only `destroy.go`'s line for F7 and no repo-wide search for F1.
