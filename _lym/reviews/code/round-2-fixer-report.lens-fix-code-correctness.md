```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checking the correctness of this round's fix, which changed only `_lym/landing/summary.md`.

no findings

The fix added or changed no code, signature or test. I checked the new claims against the code already in context, and they hold:

- **Storage:** `board.json` keeps the handle and state under `foreign_waits`, and `foreignMarks` keeps only the unread marks and the owed render.
- **Unread wait:** `driverWaiters` does not filter by owner machine, so a dobby on a machine that has the hub can record the awaited entry as done, as the text says.
- **File split:** the retired-key reads were in the base `store.go`, and `legacybeam.go` now describes itself as reading them.

Outside my lens: the first line of the rewritten "Only hubs on this machine are read" bullet looks slightly over 120 characters.

Extra tool calls: none; no throwaway repositories created.
