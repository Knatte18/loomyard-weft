```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals that were fixed as proposed (F1 built part, F3 to F5) through the fix-proposal lens.

I found no wrong result in F3, F4 or F5. In F4, shortcuts and every go-git object method the reads use still record the lookup. In F5, the timer and `time.Since` read the same monotonic clock, so a legitimate release is not skipped.

1. **LOW**: the `releaseIdle` comment in `internal/gitrepo/gogit.go`.
   - It says "A timer that fired while a read held the lock is stale: that read restarted the wait".
   - With F4 applied, a ref or config read holds the lock without restarting the wait.
   - The code still behaves correctly, since `lastArmed` is old and the cache clears. The sentence holds only for a read that looked up an object.

2. **LOW**: `boundWaitingHeap` in `cmd/lym/main.go` (F1, proposal (a)).
   - `debug.SetGCPercent(50)` overrides the environment's `GOGC` unconditionally.
   - With `GOGC=20` or `GOGC=off` set, a marked command raises or re-enables the target, although the comment says it "lowers" it.

3. **LOW**: `WaitingProcessAnnotation` in `internal/clihelp/annotations.go` (F1, proposal (a)).
   - Its comment says it marks "a process that spends its life waiting".
   - `step`, `run`, `gate test --wait`, `gate run-detached` and `card-verify` can also do their work in-process: parsing, git reads, reading run output. Those runs now pay more collector CPU for a memory gain nobody has measured. The proposal applied the bound "where a waiting verb starts its wait", but the fix applies it at process start.

4. **LOW**: the set of marked commands (F1, proposal (a)).
   - The proposal's verb list leaves out `lym creel daemon --hub-path` (`internal/creelcli/cli.go:932`), a long-lived process that waits.
   - It also leaves out `webster await-batch` (`internal/webstercli/awaitbatch.go:26`).
   - Neither is marked, although the finding asked for the bound on "lym's waiting processes".

Outside my lens: the edited line in `_lym/landing/summary.md`, "one timer per store that each object lookup's read resets", reads garbled.

No throwaway repository was created.

Tool calls (3):
- `grep` of `internal/shortcutcli` and the waiter identifiers: my context did not show how shortcut commands carry annotations.
- `grep` of the `Use:` strings of waiting verbs: my context did not list the other waiting commands.
- `sed` and `grep` of `shortcut.go`: my context did not show that a shortcut runs a fresh root, so the target's annotation applies.
