```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I stepped through each function and branch the diff adds or changes.

**Function or branch, the case I ran, correct or not**

- **`Board.SetStatusPushed`** (`internal/boardengine/board.go:248`)
  - `Config.BackoffSleep` nil: `SyncOptions.BackoffSleep` is nil and `pushJob.sleep` falls back to `time.Sleep` (`internal/fabricengine/pushclassified.go:216-220`). Same as before. Correct.
  - A no-op sleep: each transport retry calls it and returns at once. Correct.
- **`New(cfg)`** (`internal/boardengine/board.go:52`)
  - `cfg.BackoffSleep` set or nil: copied onto `b.backoffSleep`.
  - `ApplySkipEnv` (`internal/boardengine/skipenv.go:13-21`) changes only `SkipGit` and `SkipPush`, so the field survives. Correct.
- **`SetOwners`** (`internal/boardengine/ownerset.go:142`)
  - `req.BackoffSleep` nil: real sleep, as before.
  - Non-nil: it reaches the Bolt push's job sleep.
  - `req.Sleep` still covers only the held-lock wait, so the two seams stay apart. Correct.
- **`HandOverTips` notifier selection** (`internal/fabricengine/handover.go:128-137`)
  - `req.Notifier` nil and none installed: no notice, mark still written. Same as before.
  - `req.Notifier` nil and one installed: posts through the installed one.
  - `req.Notifier` set: posts through it and ignores the installed one.
  - The notifier returns an error: it is logged, and the mark is still written as before. Correct.
- **`PushRun`, `options.Notifier = push.Notifier`** (`internal/pairteardown/handover.go:117`)
  - Nil: `SyncOptions.notifier()` falls back to the installed notifier (`internal/fabricengine/failedpush.go:47-51`). Production is unchanged.
  - Set: the failed-push records written at `pushanchored.go:444` and `:515` and `pushclassified.go:615` mail through it. Correct.
- **`PushRun`, single-takeover branch:** passes the whole `push` to `HandOver`, so `Notifier` now reaches `HandOverRequest`. Correct.
- **`PushRun`, takeover-pass loop** (`internal/pairteardown/handover.go:142`)
  - It now passes `BackoffSleep` and `Notifier` along with `PrimeRecords: true`.
  - With nil values from production it behaves as before.
  - `HandOver` never reads `BackoffSleep`, so that field has no effect there. Not wrong. Correct.
- **`HandOver`** (`internal/pairteardown/handover.go:258-265`)
  - `push.Notifier` nil gives a nil `request.Notifier`, which falls back to the installed notifier. Correct.
  - Error paths are unchanged.
- **`HandOverOwnedElsewhere`** (`internal/pairteardown/handover.go:304-322`)
  - Production `RunPush{}`: `seams` is the zero value. `pushOwedRunCommits` sets `LockWait = StatusPushLockWait`, the same as the old `RunPush{LockWait: StatusPushLockWait}`. The `HandOver` call gets `RunPush{}` as before. Correct.
  - Caller passes `LockWait`, `InsidePair` or `Parent`: these are dropped by design, as its doc states. Correct.
  - Origin read fails: error returned before any push. Unchanged.
  - Failed owed push: wrapped as "push its owed commits". `ErrHandedOver` maps to nil. Unchanged.
- **`pushOwedRunCommits`** (`internal/pairteardown/handover.go:326-344`)
  - `push` is a value copy, so setting `LockWait` does not change the caller's value.
  - The prime push and the pair push both get the seams. The pair-gone and lookup-error paths are unchanged. Correct.
- **Callers** in `battencli`, `beamcli` and `loomcli`: each passes `RunPush{}`, which matches the old behaviour. Correct.
- **Test helpers**
  - `recordNotices`: its notifier is called synchronously inside `state.UpdateJSON` or `HandOverTips`, with no concurrent appends to its slice. Correct.
  - `handOver`: forces `skipBackoff`.
  - `run`: forces `LockWaitUnbounded` and `skipBackoff`, keeping the old lock wait.
  - `runPrime`: passes a recorder whose lines it discards, so no installed notifier is reached. Correct.

**Findings**

1. **LOW, design.** `internal/pairteardown/handover.go:303` (the `HandOverOwnedElsewhere` doc line "Of push it reads only BackoffSleep and Notifier, which serve every push and notice of the hand-over"). A supplied `BackoffSleep` never reaches the hand-over's own pushes:
   - The owner archive tag pushes call `pushArchiveTag(rec, dir, tag, nil)` (`internal/fabricengine/ownerarchive.go`, in `archiveOwnerTip`).
   - `nil` makes `gitrepo.PushWithRetryReasons` sleep for real, with jitter (`internal/gitrepo/pushretry.go:124`).
   - `HandOver` passes only `Notifier` to `HandOverRequest`, and never reads `BackoffSleep` (`internal/pairteardown/handover.go:258-265`).

   So the stated contract is false for the archive-tag retry on a "missing necessary objects" refusal. The rows touched here do not reach that path today.

Tool calls:
1. `internal/fabricengine/pushclassified.go` 200–222 plus a grep of Bolt and job construction: to confirm that `SyncOptions.BackoffSleep` reaches the Bolt push's retry sleep, which the manifest had not shown.
2. `internal/fabricengine/pushclassified.go` 975–1010 plus a grep of the Bolt pull: to check whether the ceiling-path job that drops `opts` lies on a path the diff changes. It does not, since that code is untouched by the diff.
