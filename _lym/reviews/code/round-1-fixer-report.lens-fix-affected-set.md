```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix, covering every member of each set-shaped finding.

**Findings left unchecked by their own search:** F6, F7, F8, F10 and F13. I judged these from context only and saw no uncovered member. F1, F2, F3, F4, F5, F9, F11 and F12 were checked.

**Findings**

1. **LOW**: F11's set, the `startOrch` doc comment. `internal/beamcli/cli.go:499-500`, the `lym beam start` help, still says "A dobby or orch that is live already is left alone, so the verb is idempotent."
   - A live orch whose run fails the account check is now relaunched by that verb, as the corrected `startOrch` comment says. This operator-facing copy of the claim was not updated.

2. **LOW**: F4, `restartForWatcher` in `internal/orchcli/watch.go`. The dropped restart is a new outcome that the restart contract does not describe.
   - `internal/orchengine/restart.go:13-14` says each restart "returns the state it saved on the new strand".
   - A dropped restart saves nothing and returns the persisted state, which can still name the removed strand.
   - `restartOnTurnEnd` then logs "restarted the orch's session" for it (`restart.go:64`).

3. **LOW**: F4, `start.lock` now has another holder, the watcher's restart, which holds it across a whole session launch (`move-account` holds it too). The texts that name the holders were left as they were:
   - `internal/orchcli/stop.go:106` refuses with "still held by a running `lym beam start`".
   - `internal/orchcli/status.go:72` and `:77` say "a `lym beam start` or `lym orch stop` is running".
   - `stop.go:21` and the `stop` help ("it waits for a running start up to a minute") say the same.

4. **LOW**: F5's set, the keys `account set` writes against a shadowing local layer. `refuseLocalOrchAccount` covers only `account`.
   - A local file holding `task_account: ""` reads as unset in `OwnTaskAccount` (`set && value != ""`), so `set` writes `task_account` to the worktree file.
   - The local `""` wins in `TopLevelValue`, so the lookup skips that place's `task_account` and falls to the new `account`. The tasks then move, although the verb reports the task account it wrote.
   - This needs an explicitly empty local value, so it is unlikely.

No other uncovered member found:
- **F1/F2:** the only path that relaunches after a renewal on a live strand is `renewOrchAccount`.
- **F3:** the `StartRelaunch` branch is the bring-up path that resumes a recorded run on a dead strand.
- **F9:** `moveAccount` is the only move path.
- **F12:** no other "ran under" text describes the written task account.

**Tool calls**
1. Grep for sibling phrasings ("left alone", "ran under", "next bring-up") across code and docs; my context held only the edited files.
2. Grep for relaunch and strand-removal sites, plus `status.go` lock use; `status.go` was not in context.
3. Grep for `RenewLaunchedAccount`, renewal types and `account.json` users, to find other implementers and writers.
4. Read of `internal/beamcli/cli.go` around line 500; call 1 showed only one line of the help text.
5. Grep for `start.lock` holder descriptions and the restart contract in `orchengine`; `orchengine/doc.go` was not in context.

No throwaway repositories created.
