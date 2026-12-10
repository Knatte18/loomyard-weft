```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (`runQueueUpkeep`, `queueUpkeepOrder`, step 1b2a in `landUnderLock`, the new test).

No findings.

I traced each changed path with a concrete input:

- **Nil queue:** with `Deps.Queue == nil`, `runQueueUpkeep` returns nil and `landUnderLock` goes on to step 1b2b. This matches the old `if fz.deps.Queue != nil` guard.
- **Backstop error:** `Backstop` returns an error, and `runQueueUpkeep` returns `landingshed: <finalize>: finish an earlier landing's records: <err>` before it calls `Prune`. `landUnderLock` then returns `fail(ctx, finalizeName, err)`. The text and the short-circuit are the same as before.
- **Prune error:** `Backstop` succeeds and `Prune` errors. `runQueueUpkeep` returns `landingshed: <finalize>: prune the landing queue: <err>`, and `landUnderLock` fails with it, the same as before.
- **Both succeed:** with both calls succeeding it returns nil, and the order is `Backstop` then `Prune`, the same as before.
- **No signature changed:** the other `Backstop` call, at `internal/landingshed/parentalign.go:289`, is untouched. `go vet ./internal/landingshed` passed, so `fmt` is still used in `finalize.go`.
- **New test:** `TestQueueUpkeepOrder_BackstopsBeforeItPrunes` failed while the order was swapped (`queueUpkeepOrder() = [1 0]; want [0 1]`, `finalize_queue_test.go:79`). With the order restored, `git diff` shows `{upkeepBackstop, upkeepPrune}`.

I made no further tool calls and created no throwaway repository.
