```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1–F3 change set for agreement with its surroundings (fix-consistency lens).

Findings:

1. **MEDIUM** — `internal/kwinplace/flow.go:269`, the new warning "the script armed before the launch never saw the window, so the placement after the launch moves it".
   - **Summary:** the message states a consequence that does not hold on one path.
   - **Evidence:** `Flow.disarm` also runs from `Place` at `flow.go:199`, after the window never showed (`awaitWindow` failed, `placeWindow` returned the transient error).
   - **Why it fails there:** no placement follows the launch, since the window was never found. The log then claims the window gets moved.
   - **Where it holds:** on the `flow.go:225` path, where the window did show.
   - **Fix:** drop the consequence clause, for example "the script armed before the launch never saw the window".

2. **LOW** — `internal/kwinplace/parentwait.go:47`, the "did not finish within %s" message, which reads `f.parentWait`.
   - **Summary:** the give-up reason can now be wrong.
   - **Evidence:** `awaitParentBeforeLaunch` clamps `deadline` to the ctx limit minus `armScriptLockWait`. The waiter still has `parentWait = armParentWait`, so a clamped wait reports "within 3s" after waiting less. The log's `reason` carries this text.

3. **LOW** — `internal/kwinplace/arm.go:45-47`, the first `f.Query` error in `ArmDesktop`.
   - **Summary:** this error still returns unwrapped.
   - **Evidence:** the twin re-query in `awaitParentBeforeLaunch` is now wrapped with its step. F1's complaint was a bare `context deadline exceeded` in the log, and this call can produce the same bare error.
   - **Not in scope of F1's fix text, but it is the sibling left as it was.**

No other disagreements:
- The `ArmDesktop` doc comment, `doc.go` and `Runner.Arm`'s comment match the new behaviour.
- The old test row name appears nowhere else in the repo.
- Both `Disarm` signatures are unchanged and `Disarm` has no caller outside the package.

Further tool calls (1):
- `grep` for the old test row name and the "armed before the launch" / "not seen to unload" strings across the repo. My context lacked a repo-wide view of these cross-references.
