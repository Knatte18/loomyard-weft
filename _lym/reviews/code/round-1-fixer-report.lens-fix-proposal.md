```yaml
lens: fix-proposal
outcome: reported
```

**Findings:** no findings. I built these cases and none broke:

- **F1:** `ReapInheritedChildren` runs only on a swapped start that holds the lock, before the probe and any spawn. A swapped start that loses the lock returns earlier, so it never reaps. On a platform that cannot list processes the call returns `nil, nil`.
- **F2:** `await` calls `holdProvisions` only after the active runs have ended, so a provision waits only for the swap's probe. A swap that succeeds cancels the server context, and a waiting provision then returns the restarting refusal. A swap that fails calls `releaseProvisions`, which closes the channel and wakes the waiters. A double close of the spool already happens today, because `storeGo` and the connection's `AfterFunc` both close it.
- **F3:** A server started as `lymfarm.previous`, whose installed `lymfarm` is broken, has the broken file overwritten by `swap` and restarts as `lymfarm`. `connected` then removes `lymfarm.previous`, which is no longer the running binary. If the swapped start's probes fail, `restorePrevious` renames `previous` onto `opts.RunnerBinary`, which is now the installed path, so it still restores. The `keepsOwn` branch also restores correctly when the second rename fails.
- **F4:** After removing `forgetRefusedUpdate`, a build refused for a transient cause stays refused until the caller's build changes. That is what D7 says and the review asked for. The remaining "start the farm again from its shortcut" texts in `update.go:192`, `update.go:372` and `update.go:382` are not recorded as refusals, so they stay true.
- **F5, F6, F9, F12:** The `awaited` and `closedBy` helpers have a failure-only deadline, so they add no timing dependence to a passing run. The red-check shows each test fails with its code broken.
- **F8:** The `synctest` bubble creates the hold channel and the context inside it, so `synctest.Wait` sees the goroutine as durably blocked. The test fails when `enterProvision` stops waiting.
- **F7, F10, F11, F14:** No conflict with sibling text or tests. The `grep` found no other test asserting the old "start again from shortcut" wording for a refusal.

One thing I did not check: `farmlisten`'s tier1 tests, if any assert the old refusal wording. The `grep` over `internal/farmlisten` found no such string.

**Tool calls (1 of 6):**
- `grep` for "its shortcut", `forgetRefused` and "try again" in the farm packages: to check that no test or message still depends on the removed clear-on-start behavior or the old way-forward text, which my context did not show for `farmlisten` and `gatecli`.

I created no throwaway repository.
