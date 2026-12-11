```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that the record's decisions meet.

**Paths traced, per decision**

- **D5 step 4 → `gitrepo.UpdateRemoteBranchLeased`:** after a successful push, `recordLandedPush` → `recordPush` → `moveTrackingRef` moves the tracking ref to the new tip with `update-ref -m "update by push"`. Survives for the push. **Breaks** D6 on the machine that did the rewrite (F1).
- **D6 last-held tip ← `trackingReflog` / `fabriccore.TrackingValues`:** the read starts at the newest `update by push` entry and drops everything older. On other machines it survives, since their newest push entry is their own earlier push and the fetched read tip comes after it. On the rewriting machine it **breaks** (F1).
- **D6 ← the Bolt pull rule, `JudgeBranch` and the push retry (`holdBackRewound` / `classifyRewrite`):** today the rewrite classification runs only for `RepoCode` (`originreconcile.go:235`), and the record says it extends this. Survives as a design statement.
- **D7 reflog expiry vs `refs/remotes/origin/HEAD`'s reflog:** **breaks** (F2). That reflog is a separate log that still reaches the old commits.
- **D7 pruning ← housekeeping's compaction:** `housekeepStores` has one production caller, `runners.go:658`, under `SeamPairHandOver`, which is pair teardown. On a machine that removes no pair, nothing ever prunes. **Breaks** the reclaim purpose on such machines (F3).
- **D7 expiry of the board branch's reflog vs `unmadeOriginCommit` (`pushclassified.go:454`):** that function reads only a code branch's reflog. Survives.
- **D7 expiry vs housekeeping's own reflog expiry:** gc expires only past git's default expiry and never undoes an earlier expiry. Survives.
- **D6 / D7 vs the `TrackingValues` truncation at the newest push entry on other machines:** expiring that entry after a realign is harmless, because by then the tracking ref already points at the new tip. Survives.
- **D2 / D3 vs `EndedSetNext`, the only reader of history:** the record covers this in Constraints. Survives.
- **D4 stamp vs `CacheTrimState`:** the job keeps a separate stamp. Survives as stated.

**Findings**

1. **F1. BLOCKING. Class: design. Location:** `_lym/discussion/decision-record.md` D6, first bullet ("the newest entry of the tracking ref's reflog that the local head descends from… The existing tracking-reflog read… reads it") together with D5 step 5.
   - **Summary:** on the machine that pushed the squash, the leased push writes an `update by push` entry naming the new tip S to the tracking ref. The existing read stops at the newest push entry, so it returns only [S]. The local head does not descend from S, so no last-held tip is found. That machine's own realign in D5 step 5 then falls through to `BoltSkipDiverged` instead of replaying or moving. The record says the existing read can be reused unchanged; it cannot.
   - **Evidence:** `internal/gitrepo/pushdestination.go:22` (`PushReflogSubject = "update by push"`), `internal/gitrepo/pushdestination.go:146` (`update-ref -m PushReflogSubject`), `internal/gitrepo/push.go:430` (`recordLandedPush` after the leased push), `internal/fabriccore/rewrite.go:43-44` (the loop breaks at the push subject), `internal/fabricengine/reflog.go:13`.
   - **Fix:** D6 states how the last-held tip is read past the squash's own push entry. For example, it reads the whole reflog, or treats a leased-squash entry differently. Alternatively, D5 hands the read tip to its own realign explicitly.
2. **F2. MEDIUM. Class: design. Location:** decision-record.md D7 ("those of the board branch, its tracking ref and the Bolt worktree's HEAD") and the acceptance criterion "no old commit is reachable from any ref or reflog of either clone".
   - **Summary:** `refs/remotes/origin/HEAD` keeps a reflog of its own, and that reflog still reaches the old commits after the three named reflogs expire. So the old history stays alive, and the tier1 criterion as written would fail.
   - **Evidence:** the live store has 20036 entries in `refs/remotes/origin/HEAD`'s reflog, the same count as `origin/main`. In a throwaway clone (`.scratch/gitcheck-existing-paths`), I rewrote origin, fetched, reset, and expired the reflogs of `refs/heads/main`, `refs/remotes/origin/main` and HEAD. `refs/remotes/origin/HEAD`'s reflog still held the old commit, and `rev-list --reflog --all` still listed it (count 1).
   - **Fix:** D7 expires every reflog that names the old history, `origin/HEAD`'s included. A simpler alternative is to expire the unreachable entries of all reflogs (`--all`) and state that bound.
3. **F3. MEDIUM. Class: design. Location:** decision-record.md D7 ("Housekeeping's existing compaction prunes the objects later") and the Open risks gc line.
   - **Summary:** housekeeping's compaction runs only from pair teardown. A machine that tears down no pair, such as a secondary machine, never prunes the squashed history. The Open risk names only the "always a live pair" case, not machines with no removals.
   - **Evidence:** `internal/fabricengine/runners.go:652-658` (`SeamPairHandOver` → `housekeepStores`) is the only non-test caller, and `pattern/PATTERN-fabric-boundary.md` says `Topology.Remove runs housekeepStores`.
   - **Fix:** D7 either states this bound in Open risks or names a trigger that reaches every machine.

**Tool calls**

1. Read `moveTrackingRef` / `PushReflogSubject` and the callers of `housekeepStores`: the manifest lacked the reflog subject the push records and who runs housekeeping.
2. A git check combined with reading `runners.go` 640–662. The guard refused it for using `--amend`, so nothing ran.
3. Read `runners.go` 640–662 and ran a git check in `.scratch/gitcheck-existing-paths`. The check failed on the bare repo's default branch.
4. Re-ran the git check in `.scratch/gitcheck-existing-paths`, to see whether `origin/HEAD`'s reflog survives the D7 expiry. The manifest showed only the live count.

Throwaway repository created: `.scratch/gitcheck-existing-paths`, made and removed in calls 3 and 4.
