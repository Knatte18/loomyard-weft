```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code (F1 `installHostWaitLimit`, F2 `runCoreWithin` and `awaitHost`, F3 comments).

I found two points, both LOW. Neither is a defect, and neither is a finding.

- **F2, `runCoreWithin` loop:**
  - A held call drops its mark with `done()`, and the next `awaitHost` runs unmarked.
  - An unheld call breaks out with the `done` of that iteration, and `defer done()` runs after the loop.
  - An empty host or no installed gate gives `held == 0` on the first pass, so the loop runs once.
  - A refusal returns before any `done` is held. The mark of the held iteration was already dropped, so nothing leaks.
- **F2, `awaitHost` budget:**
  - `limit` is `max(0, installed()-spent)`, and `Gate.Wait` refuses when `waited+remaining &gt; longest`.
  - So the sum of the waits across reads cannot pass the installed cap.
  - `total = spent + waited` is returned on every path, including the unreadable-wait and refusal paths. `spent` is returned on the paths that skip the wait.
  - A limit of zero after the budget is spent refuses any new standing wait, as intended.
  - `waited, started, err :=` reuses the named result `started` and the `err` already declared. The package built and vetted, and the gate was green.
- **F2, callers:** `awaitHost` has no other caller (the earlier grep showed only `gitexec.go`), so the changed signature breaks nothing.
- **F1, `installHostWaitLimit`:**
  - Every strand process that is not internal or detached now installs a cap. A failed `CwdFrom` or `Resolve` gives empty `configengine.Dirs` and `KeepWarm` answers a bounded cap, with the fallback logged at Debug.
  - Resolution now runs lazily inside the `OnceValue`, at the first wait, not at install time.
  - `CwdFrom` takes the injected cwd, which is fixed in `ctx`, or falls back to `Getwd`.
  - If a process changes directory between install and the first wait, the lazy read could see a different directory. Nothing in the changed code does that, so I rate it LOW and not a finding.
- **F3:** comment-only changes. The text matches the key's use, with `NetworkWaitCeiling` fed from `timing.Ceiling` as the review states.
- **Tests:** the fix added none, and the review asked for none. The existing pause-hold test (`gitexec_unix_test.go:72`) still holds. After the pause lifts, the loop goes round once more, `Network` returns held 0, and the command runs.

Tool calls beyond context: one, `grep` of `CwdFrom` in `internal/lymcwd`, to see whether the lazy resolution reads a cwd that can change. The context did not show that function.
