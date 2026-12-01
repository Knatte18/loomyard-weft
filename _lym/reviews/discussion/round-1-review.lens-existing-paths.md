```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that also write or read each state the record changes.

**Paths traced, per decision**
- D5 rows vs `PickAccount`'s `dropAbsentWorktrees`, which today prunes the entry of every worktree the hub no longer holds: **breaks**. The record says nothing about pruning `rows`, so a stale row can outlive its worktree.
- D5 rows vs the old `worktrees` map, which is left as it is and no longer read: survives.
- D5 vs the adopt and batten creation paths, which today call `PickWorktreeAccount` with `keepEntry`: survives as long as the record keeps "a rebuild keeps its row". It breaks together with the pruning gap above.
- D9 vs `switchAccountAtLimit` → `retryAPIError` on the Wait path: survives, because D9 places the wait there.
- D9 vs `switchAtLoadLimit` on the start path, a usage limit at the skill-load turn: **breaks**. A false switch leaves the turn end to the load hold, which counts it, and the record adds no wait there.
- D9 vs orch restart, where `orchengine/restart.go` calls `SwitchAccountOnLimit`: survives. A false answer restarts nothing, and the orch watcher keeps its own wait, as D9 says.
- D6 vs orch Resume after an `auto` switch: survives. `SwitchAccount` rewrites the account, and D6 keeps an `auto` row's account at the next launch.
- D7 vs the status line command, which `statusLineCommand(lymPath, launched.Account)` bakes in at each launch: survives. It passes `default` or `<n>` at the next launch.
- D7 vs `resolveLaunchAccount`'s fall-through to `env.vars` `CLAUDE_CONFIG_DIR`: replaced by D7 as stated, so it survives.
- D4/D7 vs `transcriptread.go`, which also searches the env module's `CLAUDE_CONFIG_DIR`: **breaks** for sessions launched under that directory before the change.
- D7/D9 vs `account.json` that older launches wrote with account names: **breaks** at a resume across the landing, because `SwitchAccount` will read a name where a number is now expected.
- D8 vs usage records keyed by old account names: these become orphaned, an unread account counts as unused, and the effect passes once new readings arrive. This holds by D8's own rule, so it is not a finding.

**Findings**

1. **MEDIUM, design. `decision-record.md` D5 (lines ~127–137).** D5 never says when a row is dropped.
   - Today `PickAccount` drops the entry of every worktree the hub no longer holds, and that drop goes away along with the pick.
   - So a torn-down task's row survives in `rows`. A later worktree with the same slug, such as a re-run, cannot tell a "rebuild that keeps its row" from a new worktree.
   - It then inherits a stale fixed value or a stale `auto` account, even after the entry's `account` changed on the board.
   - Evidence: `internal/shuttleengine/claudeengine/accountkeeper.go:22,41-43,100-118`.
   - Fix: D5 states which path drops a row (worktree removal or teardown), and how creation tells a rebuild from a new worktree. Add an acceptance criterion for it.

2. **MEDIUM, design. `decision-record.md` D9 (lines ~189–200) and Notes line 314.** The fixed-account wait covers only the Wait path.
   - A usage limit that ends the skill-load turn goes through `switchAtLoadLimit`. When the switch answers false, the turn end is left to the load hold, which counts it.
   - So a run on a fixed account that hits its limit at start never waits for the reset, against D9's "waits out a usage limit".
   - Evidence: `internal/shuttleengine/accountrelaunch.go:33-55` (the `switchAtLoadLimit` doc and body) and `internal/shuttleengine/loadturn.go:257-262`.
   - Fix: D9 names the start-path wait as well, or states what bounds a start-path limit. Add a criterion.

3. **LOW, design. `decision-record.md` D4 (line ~119) and D7 (line ~162).** The new transcript search covers only `~/.claude` and `~/.claude-account<n>`, so it drops the env module's `CLAUDE_CONFIG_DIR` that is searched today.
   - A session launched before landing under an `env.vars` `CLAUDE_CONFIG_DIR` loses its transcript at resume, and the relaunch falls back to a fresh session.
   - The record does not say this is accepted.
   - Evidence: `internal/shuttleengine/claudeengine/transcriptread.go:38-39`.
   - Fix: D4 states that the old directory is dropped, or keeps it in the search for runs that recorded it in `account.json`.

4. **LOW, design. `decision-record.md` D7 (line ~164) and D9 (line ~189).** `account.json` written before landing names an account by its old name, for example `work`.
   - After landing, `SwitchAccount` reads `launched.Account` as a number for the block and the exclusion.
   - So a run that spans the landing records its block under a name no account has, and its exclusion matches nothing.
   - The record is silent on reading old records.
   - Evidence: `internal/shuttleengine/claudeengine/accountswitch.go:41-56` and `accountenv.go:51-70`.
   - Fix: D7 states how a non-numeric recorded account is read: as no recorded account, so the run waits.

The decision record changed on disk during this review, and `git diff HEAD` showed no uncommitted change. These findings are against the version in my context; their line numbers may have shifted.

**Tool calls**
1. Grepped the account-file writers and read `orchengine/restart.go` and the `switchAtLoadLimit` caller in `loadturn.go`: I needed the other writers of the rows state and the start-path limit handling.
2. Read `claudeengine/accountkeeper.go` and its `AccountKeeper` callers: I needed the existing pick and prune path that D5 replaces.
3. Ran `git diff` on the decision record: the record changed on disk mid-review.
4. Read how `settings.go` renders the status line command: I needed to know how the status line names its account across launches.
