```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: I traced the code paths that already run and that meet the state each decision changes.

**Paths traced, per decision**
- D1, the `main-weft`, task weft and `archive/` refs: the main worktree's HEAD reflog has no value in `main`'s history (a sample of 400 values, checked by `merge-base --is-ancestor`). The existing `set-aside/` tags share no history with `main`. **Survives.**
- D2, `EndedSetNext`, the reader of the old `board.json` history: the record's Constraint covers it. **Survives.**
- D2/D6, `pushledger` `BoardKey`: it holds push timing per target and no board commit id. **Survives.**
- D3/D5, `UpdateRemoteBranchLeased` → `recordLandedPush` → `moveTrackingRef`, which writes `update by push`: D6's full reflog read accounts for that entry. **Survives.**
- D5 step 1, `Bolt.PushRecorded` → `pushClassified` → `retryBoltPush` → `replayBoltOntoUpstream`: D6 names this as one of its three judges. **Survives.**
- D5 step 1, `Bolt.Pull` → `pauserecord.Admit`: Admit waits at the pause gate. Taken together with the dobby tick, this **breaks** (F-B).
- D6, `BoltPullRule` → `ActionRecordsReplay` → `replayRead.readAhead` → `MergeBase`: with D6 in place it is covered. On a lym without D6 it **breaks** the record's Open risk claim (F-A).
- D6, the origin reconcile (`JudgeBranch` → `BranchNeedsReplay` → `MoveVerdict` → `replayBolt` at `originreconcilemoves.go:284`): D6 names it. **Survives.**
- D6, the absorbing push in `Bolt.Sync`/`coalescePush`: its "rebase" is the same replay through `retryBoltPush`, not a git rebase. **Survives.**
- D6, git's own reflog expiry in housekeeping's gc, full or `--auto`: D6 states the bound. **Survives.**
- D7, the reflog of `refs/remotes/origin/HEAD`: the live reflog file is empty, so the figure D7 cites is a misread (F-D).
- D7, the `set-aside/` tags a realign's conflict writes: no code deletes a `set-aside/` tag (F-E).
- D4/D8, the dobby `State` record that the per-hub stamp would sit beside: it is per prime worktree, and the cache trim's stamp lives in the same record (F-C).
- D8, `boardengine.RecordEvents` → a Bolt commit → the board pusher: a later push meets the squash through `retryBoltPush` and D6. **Survives.**
- Hub-wide config commits in `_bolt`, the synchronous `lym config` push: a rejection goes to `retryBoltPush` and D6. **Survives.**

**Findings**

F-A — MEDIUM, design, `_lym/discussion/decision-record.md:253` (Open risks, third bullet)
- **Summary:** the claim that a lym without D6 meets the rewrite "as a plain divergence and skips its Bolt pull" is false.
  - Today's `BoltPullRule` replays whenever both sides moved (`internal/fabriccore/boltpull.go:94-114`). The replay first reads the merge base (`internal/fabricengine/replay.go:590-592`).
  - On the first squash the baseline commit has no parent, so `MergeBase` returns "have no common ancestor" (`internal/gitrepo/ancestry.go:63-64`). The pull then ends in an error, not a skip, and with it `PullThenCommitWritten` fails every board write on that machine (`internal/fabricengine/bolt.go:219-221`).
  - On every later squash the merge base is the last folded commit the two sides share. The old replay then replays the whole week of local commits past it onto the new tip, thousands of commits, and pushes them back.
- **Why it matters:** the operator's call on when to turn the switch on rests on this risk statement.
- **Fix:** state the observed behaviour with these pins: an error on the first squash, and a replay of the window's commits on later ones.

F-B — MEDIUM, design, `_lym/discussion/decision-record.md:81-85` (D4) together with D5 step 1
- **Summary:** D4 does not say whether the fabric verb runs off the dobby tick.
  - The cache trim D4 points to runs on its own goroutine, so it holds no tick (`internal/dobbyengine/cachetrim.go:60, 88-94`).
  - D5 calls `Bolt.Pull`, which waits at the pause gate through `pauserecord.Admit` (`internal/pauserecord/hold.go:466-475`; `internal/fabricengine/bolt.go:268`). Its fetches and push also wait out a host outage of up to 30 minutes (PATTERN-pair-remote).
- **Why it matters:** if the verb runs inline, a pause that starts after D4's paused check, or an unreachable origin, holds the prime dobby's whole tick (`internal/dobbyengine/loop.go:900-933`). That stops runs, landings and teardowns.
- **Fix:** D4 states that the verb runs off the tick, as the trim does, and that the loop waits for it the way it waits for a trim in flight.

F-C — MEDIUM, consistency, `_lym/discussion/decision-record.md:82` (D4) and `:185-186` (D8)
- **Summary:** the line "The job keeps its own stamp per hub; the cache trim's stamp is per machine" misreads the existing state.
  - `CacheTrimState` lives in the dobby's `State` record at `Geometry.StatePath`, under the prime worktree's `.lym/beam/` (`internal/dobbyengine/state.go:81-82`; `internal/dobbyengine/geometry.go:59-60`). That is one record per hub on each machine, not a machine-wide one.
  - The record names no other home for a stamp shared by the hub's machines. On a hub with no prime owner recorded, every machine's dobby tries and keeps its own stamp.
- **Why it matters:** D8's "the previous attempt is the hub's" and its bound of at most one line per change of outcome a day then hold only per machine.
- **Fix:** name the stamp's home: the prime's `State` record, per hub on each machine. Either word D8's bound per machine, or name a store the hub's machines share.

F-D — LOW, consistency, `_lym/discussion/decision-record.md:168-169` (D7)
- **Summary:** the evidence that `refs/remotes/origin/HEAD` "keeps its own reflog of its moves" is misread.
  - In the live store, `loomyard-weft/.git/logs/refs/remotes/origin/HEAD` is 0 bytes (`ls -la` output).
  - `git reflog show refs/remotes/origin/HEAD` resolves the symbolic ref and prints `refs/remotes/origin/main`'s reflog. That explains why the count matches.
- **Why it matters:** expiring that reflog is harmless, but the stated premise is wrong, and the next round would repeat the check.
- **Fix:** drop the origin/HEAD premise, or restate it with the empty-file observation.

F-E — LOW, consistency, `_lym/discussion/decision-record.md:228` (Constraints) and `:176` (D7 bound)
- **Summary:** "keeps the old history reachable on that machine until the tag goes" implies something removes a `set-aside/` tag. No production code deletes one: housekeeping drops only `archive/` tags (`internal/fabricengine/housekeeping.go:185-214`).
- **Why it matters:** a single replay conflict during a realign keeps the whole old board history on that machine with no end.
- **Fix:** say the tag stays until the operator removes it, or name what removes it.

**Tool calls**
1. A grep of `internal/pushledger` for board/Bolt and of the `Bolt.Push` definition: I needed to know whether the ledger stores a board commit id.
2. A grep for production readers of commit history: I needed other readers of the board branch's history besides the ended-set walk.
3. The `pauserecord.Admit` definition: I needed to know whether D5 step 1's pull can block while the hub is paused.
4. History readers in three files, `Bolt.Push`/`PushRecorded`, and a sample of the main worktree's HEAD reflog checked against `main`'s root: I needed the push path and whether another worktree's HEAD reflog pins board history.
5. A grep of `coalesce.go`/`bolt.go` for "rebase": I needed to know whether the coalesced push runs a git rebase that D6 does not cover.

I created no throwaway repository.
