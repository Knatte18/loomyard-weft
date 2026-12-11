Task: check the claims the fix added or rewrote in cards 2 and 5 against the code.

**Findings**

1. **MEDIUM** — card 5 step 2 and the Create list, `runBoltSquashOwedPush` "calls `NewBolt(action.Path).PushRecorded(env.sync, env.rec)`".
   - Card 2's rule lists `ActionBoltSquashOwedPush` with no `Path`. Its bullets name `Path` only for `ActionBoardPull`, and `Action` gains only the import and push fields.
   - The runner reads `action.Path`, which the rule never sets, so it would build a Bolt at an empty path.
   - Evidence: `internal/fabricengine/hubpull.go:98` uses `action.Path` only because `internal/fabriccore/hubpull.go:99` sets it.
   - Fix: card 2 should say the owed-push action carries the board `Path`.

2. **MEDIUM** — card 5 step 2: "the `afterPull` hook runs after it when set".
   - The pull is now the existing `runBoardPull` (`internal/fabricengine/hubpull.go:96`), which has no hook call and is shared with the hub pull.
   - Only the first pull should run `afterPull`, so no site now runs it. The Diverged test row depends on it.
   - Fix: name the site, such as the tips field reader running the hook first, or a squash-specific pull runner.

3. **LOW** — card 2 says the facts hold the board path, and card 5 sets `env.sync = opts` "as `pull.go:195` does".
   - Line 195 reads `env.fabric, env.sync = f, opts`, so the cited pattern holds.
   - The claim that `runRule` takes `env.sync` from the runEnv I could not confirm. I did not read `executor.go` past line 82.

**Checked and holding**
- `runBoardPull` produces `Produced.Pulled` with `Skip`, `SkipDetail` and `Err`.
- `Outcome` carries `Err`, and `Produced` is a field of it.
- `countRun` and `ranKind` exist.
- `ActionBoardPull` exists and takes `Path`.

**Tool calls**
1. `grep` of `func runRule` in `internal/fabricengine/*.go`, to see how a failed runner is handled. The output cut off before the runner-error handling, so that point is unconfirmed.

No throwaway repositories created.
