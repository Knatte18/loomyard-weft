```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's lock-order and fetch-placement changes force outside the changed lines, covered or not.

**List: per change, the set found, covered or not**

1. **`Bolt.Pull` and `Bolt.PullThenCommitWritten` fetch with no lock held, then take the push lock and only then the write lock** (`pullFirst` is replaced by `fetchForPull`, `pullLocked` and `pullFetched`).
   - Callers: `boardengine/board.go:279`, `boardengine/ownerset.go:51,176`, `boardengine/registrysetter.go:178`, `hubreconcile/walk.go:287`, `fabriccli/fabric.go:702`, `cmd/lym/stencilseed.go:138`, `beamcli/dobbydeps.go:944`, `fabricengine/hubpull.go:54`, `adoptcli/caller.go:50`, `battencli/catchup.go:176`, `machinecli/cli.go:137`.
     Signatures, skip values and the `fetch_failed` text are unchanged, so every caller is covered.
     None of them holds `board.lock` when it calls: `boardCriticalSection` and `commitDirty` release it before any pull or push.
   - Caller comments:
     - `hubpull.go:20` ("Bolt is pulled under the board write lock") still holds, since the replay runs under it.
     - `fabric.go:695,725` and the `--hub` help text at `weft_verbs.go:466` still hold.
     - `ownerset.go:236` ("The caller holds the board write lock") still holds: the write runs under the lock that `pullLocked` returns.
   - The other blocking `board.lock` holders, `heddleengine/render.go:191`, `heddlecli/verbs.go:567`, `boardengine/sync.go:71` and `board.go:112`, do local work only.
     None waits on `lym-push.lock` while it holds `board.lock`, so no path is left in the old order. Covered.
   - Tests that assert it: `boltpullfirst_integration_test.go:140-155` (one gate wait before the write lock) and `:607-660`. Covered.
   - `docs/research/weft-main-push-race.md:14,65,67` still describes `pullFirst` and the old write-then-push order.
     It is a dated research record, not a rule document, so I raise nothing.
2. **`lockWeftForReplay` order is now push lock, then weft write lock.**
   - The other holders keep the same order: `HoldPairPushLock` with `commitRunStatus` (`landingdeps.go:608-614`) and `takeoverLanding.lock` (`takeoverwrite.go:291`).
   - `tryRecordsLocks` and `waitRecordsLocks` (`originreconcilemoves.go:60,202`) only try-acquire and hold nothing between tries.
   - The blocking weft-write holders, `commit.go:220`, `commitweftpaths.go:54`, `anchormarker.go:55`, `addanchor.go:74`, `anchorchange.go:441`, `pull.go:790` and `recordsgit.go:196`, take no push lock under it. Covered.
3. **`retryBoltPush` and `retryWeftPush` release the write lock before `PushRebaseFree`.**
   - `PushRebaseFree` (`gitrepo/push.go:262`) takes no push lock and does not touch the worktree.
   - Callers: `bolt.go:147`, `coalesce.go:212`, `pushanchored.go:336`. Signatures are unchanged. Covered.
4. **Package doc rule at `doc.go:169-172`.** Not covered: the new statement is contradicted by the merge verb (F1).
5. **Repository rules, commit messages, stencils and PATTERN.**
   - The `Root-Cause:` trailer is present on `f74d074b8`.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed: the test change replaces a sleep with a poll and adds an assertion.
   - No stencil is changed and no PATTERN change is declared.
   - `PATTERN-gitrepo-client-boundary` still holds, because `Fetch` takes the remote-refs lock itself (`gitrepo/pull.go:55`). Covered.

**Findings**

- **F1 — MEDIUM, consistency.** Location: `internal/fabricengine/doc.go:169-172`.
  - Summary: the new rule says the weft write lock "cover[s] local work alone, and a records or board write never waits on a fetch or a push through them". The merge verb still holds the weft write lock across a fetch, so the statement the diff adds is false.
  - Evidence:
    - `doc.go:552` says "`Merge` takes the combined write lock before its sync step".
    - `doc.go:546` says the pre-merge sync step "re-decides it after its own fetches".
    - `merge.go:371` runs `f.code.Fetch()` in that sync step, and `merge.go:161-173` takes the weft write lock in `PhaseUnderLock`.
  - I did not confirm under my tool cap that line 371 runs inside `PhaseUnderLock`; the doc text says it does.
  - The same holder is left out of the entry's "never hold … the weft write lock across … a fetch", which is the scope lens's to judge.
  - Fix: move `Merge`'s sync-step fetch outside the weft write lock, or narrow the doc sentence to the pull and retry paths and name the merge verb's fetch as an exception.

**Tool calls**

1. Searched `.go` and `.md` files for comments and docs stating the old lock order: the manifest held only the changed files' text.
2. Searched `pattern/` and the callers' comments for lock-order statements: the callers' doc comments were not in the manifest.
3. Read the `hubpull.go`, `ownerset.go` and `doc.go:545-560` comments, and searched specs and plugins for `pullFirst` and the lock-order wording: I needed the exact wording to judge whether each is stale.
4. Searched `doc.go` and the pattern files for fetch and push-lock rules: to check the new doc rule against the package's other rules.
5. Searched `merge*.go` for the fetch under `PhaseUnderLock`: to ground F1's claim that `Merge` fetches under the weft write lock.
