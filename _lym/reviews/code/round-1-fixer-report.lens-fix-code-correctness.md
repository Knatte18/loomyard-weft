```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens `fix-code-correctness`).

I found one finding.

**LOW**: `internal/reedcli/barpush_test.go`, the doc comment of `TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal` ("its removal wakes nothing") and the `"remove"` event step.
- **Summary:** the test pins that a removal forgets no pushed state, but not that it wakes nothing.
- **Evidence:** the `remove` event is sent at 23.5s and followed at once by `roster.leave` and `roster.enter`, which wake the push for 24s anyway. If the `remove` branch called `wakeSoon()` before its `continue`, the recorded calls would be identical and the test would pass.

The other changed paths held when traced by hand (nothing was run):
- the discover-signal forget;
- the per-entry forget through `DeleteFunc` on a cloned map;
- the draining of the `entered` token;
- the button-place re-read;
- the directory pins when there are no action buttons, for which the parent's earlier grep showed no Go reader of `@lym_button_dir` outside the render and the format and click lines.

I made no further tool calls and created no throwaway repository.
