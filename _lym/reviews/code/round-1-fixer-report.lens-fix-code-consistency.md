```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the round-1 fix change set.

Findings whose set I left unchecked: none (F2 is a decision finding and was not fixed; F5 and F7 are single sites).

1. **MEDIUM.** Changed text: `internal/pairteardown/teardown.go`, `removeGoneLaunchScripts` and the new `endReedSession` doc.
   - **Summary:** F4's premise covers "any worktree removed without Down", but only the pair teardown path now deletes the launch scripts.
   - **Evidence:** the watchdog reaps the orphaned session of a vanished worktree through `dispatchReap` → `reedengine.ReapSession` (`internal/reedcli/watchdog.go`), which removes nothing under `reed-launch`. A worktree removed by hand, with no later teardown of that slug, still leaves `<user state dir>/lym/reed-launch/<hash>` behind. `dispatchReap` is given the session name and no anchor path, so closing this needs more than one call. Otherwise the fixer-report should name it as a remaining bound of F4.

2. **LOW.** Changed text: `internal/websterengine/auditseverity_test.go`, the fixture's new `.lym/` ignore and the created `.lym/reed/reed.json`.
   - **Summary:** the fixture creates a file for `module scratch file` only, so the sibling row `other module lock` still passes with the `.lym` run-dir entry removed.
   - **Evidence:** `.lym/shed/run.lock` is never created, and `ignoredPath` (`git status --porcelain --ignored`) reports nothing for an absent path, so the row falls through to `correctness`. The red-check run with the classifier broken failed only `module_scratch_file`. The new test comment states this very reason.

No other stale sibling found:
- No other file path is built from a strand GUID (my search found only `launchScriptPath`).
- No live doc or test still places launch scripts under `.lym/reed/launch`; the remaining mentions are dated research records.
- The guarded-path lists in `tenter.go` and `shuttleengine/doc.go` agree.

I created no throwaway repository.

Tool calls (5):
- grep for launch-script and `.lym/reed` references: my context held only the files I had edited or read.
- grep for GUID-built file paths: my context did not hold the rest of the packages (F1's set).
- grep for session-ending paths and guard-list docs: needed for the F3 and F4 sets.
- read of `watchdog.go`'s reap path, `lymdirs` and `standalonestate` doc lines: not in context.
- read of `reedengine/doc.go`'s engine-less list and `docs/sandbox-howto.md`: not in context.
