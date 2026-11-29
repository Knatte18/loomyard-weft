```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the F1 fix against its surroundings.

1. **LOW**: `_lym/landing/summary.md`, the "Weft replays during a pull" bullet. The rewritten sentences no longer give the right cause.
   - The text now reads "`HoldPairPushLock`'s caller commits status records under a held push lock, so the two paths can no longer each hold one lock and wait on the other."
   - The "so" makes the caller's behaviour the reason there is no deadlock. The reason is that the replay never waits on one lock while it holds the other.
   - The old wording worked because it first said the replay took the same order as that caller.

2. **LOW**: `internal/fabricengine/merge.go:27-29` and `:37-38` (the `lockWaitHook` comment), and the `AwaitLockWaitForTest` comment in `export_test.go`. They are stale.
   - Both say the hook fires before "a merge verb or a replay" waits.
   - `acquirePushAndWriteLocks` now routes every Bolt pull's waits through `acquireHookedLock`, including a pull that only fast-forwards or does nothing.
   - The new board row "a held board write lock delays the write, with the push lock free" depends on this and replays nothing: it has no local commits.

Outside this change set, noted only:
- `docs/research/weft-main-push-race.md:65-67` still states the old board lock order and the old name `pullFirst`. It was already stale before this round's fix.
- A `HoldPairPushLock` caller still blocks on the weft write lock while it holds the push lock, so it can still deadlock against a pre-change `lockWeftForReplay`. That pairing already existed at the review base. The fixer may want to name it in the report.

Tool calls:
- One `grep` for the old test name, `pullFirst` and the old lock-order wording across `.go`, `.md` and `.yaml`: my context had searched only for some of these phrases, before the edits.
