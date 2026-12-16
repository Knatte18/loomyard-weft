```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes in `internal/configcli`.

## Case list

1. **`newHubCommit` (hubwide.go:233–249), write fails.** `CommitWritten` returns the write error unwrapped, `committed` is false, the pusher is never started, and the error is returned. `writeHubWide` and `editHubWide` read their own `writeErr`. Correct.
2. **`newHubCommit`, write changes nothing.** `judgeWrittenPaths` stages nothing, so `committed` is false and no pusher starts. There is nothing to push. Correct.
3. **`newHubCommit`, `FABRIC_SKIP_GIT=1`.** `CommitWritten` returns `("", false, nil)` and no spawn happens. `SpawnSync` would short-circuit on `SkipGit` anyway. Correct.
4. **`newHubCommit`, commit succeeds and `SpawnSync` fails** (`selfexec.LymBinary` error or `cmd.Start` error). `startBoardPusher` logs a Warn and the seam returns nil. `reportHubWrite` then says "edited and committed", which is true: only the push is deferred. The commit stays unpushed for the next board pusher start; the event record's `RecordEvents` → `SpawnSync` is one such start. No misreported state. Correct.
5. **`newHubCommit`, commit succeeds inside a tent or test binary.** `SpawnSync` returns nil without spawning (spawn.go:30–42). Inside a tent the dobby's tick starts the pusher, and a hub-wide write is guarded to the prime outside task sessions anyway. Correct.
6. **`newHubCommit` then `writeHubWide`'s event record.** The config commit spawns the pusher, then `layerEvents.record` → `RecordEvents` spawns again. The second pusher exits or folds into the running one (spawn.go:25–26). No race on the checkout: the pusher takes the push lock, then the board write lock (sync.go header), and `CommitWritten` released the write lock before returning. Correct.
7. **`reconcileDefaultLayer` (hubwide.go:303–338):**
   - `commitErr` set with `results == nil`: returns "reconcile: …". Correct.
   - `commitErr` set with results present: the "did not commit them" refusal is unchanged. Correct.
   - `commitErr == nil`, `committed == false`: no spawn, refresh, OK envelope. Correct.
   - `committed == true`: spawn, refresh, OK envelope. The removed push-failure branch has no remaining caller-visible meaning. Correct.
8. **`applyPreset` (preset.go:107–129).**
   - The commit seam now returns only write or commit errors. `result.failure()` covers a `writeErr` and an uncommitted `commitErr`, and the refusal carries `written`.
   - The `PushFailedError` branch is gone. `CommitWritten` never pushes (bolt.go doc), so no push error can reach this path, including through the tent route.
   - Success envelope: `language`, `message`, `written`. Correct.
9. **`startBoardPusher` (hubwide.go:256–260), nil error.** No log, returns. Correct.
10. **`assertBoardCommitUnpushed` (configcli_integration_test.go:902–913).**
    - Commit is an ancestor of `@{u}`: `Run` returns nil, `errors.As` is false, so it errors. Correct.
    - Not an ancestor: exit 1, passes. Correct.
    - Bad rev: exit 128, errors. Correct.
    - No upstream: returns early, so the assertion is silently skipped (finding 1).
    - `EnvSyncOptions` reads only `"1"` (fabric.go:107–111), and the test sets `FABRIC_SKIP_PUSH` to `""`. So the old code pushed inline in these steps, and the assertion would have failed on it.

## Findings

1. **NIT · design** · `internal/configcli/configcli_integration_test.go:905–907`
   - **Summary:** `assertBoardCommitUnpushed` passes without checking anything when the Bolt checkout has no upstream. A fixture change that drops the upstream would turn both new assertions into silent no-ops instead of failing loudly.
   - **Evidence:** the early `return` at line 906, and the helper's own doc comment at line 901: "A Bolt checkout with no upstream holds nothing of origin's, and passes."
   - **Fix:** the hubforge fixture is cloned from a bare origin, so fail with `t.Fatalf` when `@{u}` does not resolve.

No other correctness defects in the changed functions.

## Tool calls

- Grep of `EnvSyncOptions` in `internal/fabricengine`: needed to confirm how an empty `FABRIC_SKIP_PUSH` is read, which decides whether the old code pushed in the test steps. My context lacked its definition.

I created no throwaway repositories.
