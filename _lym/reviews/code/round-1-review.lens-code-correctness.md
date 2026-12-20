```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff to `internal/preflightshed/preflight_integration_test.go`. I traced each step it adds or changes with concrete data.

**Per function or branch: the case I ran, and the verdict**

1. **`requireNoStamp`.**
   - Stamp absent: `os.Stat` returns `ErrNotExist`, so nothing is reported. Correct.
   - Stamp present: `err == nil`, so `t.Errorf` fires with the step's `why`. Correct.
   - A stat error other than absence counts as "no stamp". That is harmless in a `t.TempDir` hub. Correct.
2. **Step "held hub lock warns and goes on to the check".**
   - Fresh hub, no stamp: `ensure` reads the stamp and gets `current=false` (`walk.go:53`), then calls `AcquireWriteLockWithin` with the 50ms wait. The test holds the lock, so `!acquired` returns `LockTimeoutError` (`walk.go:69-70`).
   - `EnsureOrWarn` logs and returns, and `preflight.Check` runs on the prime, so the reconcile is reached.
   - No stamp is written, so `requireNoStamp` passes.
   - The `defer Release` also runs when `CallOK` fatals, so step 2 gets a free lock: its `task` producer uses the default 2-minute wait and is not blocked. Correct.
3. **Step "unparseable config in another pair".**
   - Start state matches the deleted subtest's fresh hub: step 1 changed nothing on disk except creating the lock file and its directory, which `ensure` creates anyway (`walk.go:62`).
   - The stamp is still absent, so the walk runs:
     - the hub-wide write commits on the board;
     - the prime, and possibly pair-a, commit;
     - pair-b's `configsync.ReconcileAll` fails on `a: [unclosed`;
     - `failRestoringConfig` puts back pair-b's snapshot, which holds the same committed bytes, so pair-b is clean and has no new commit.
   - HEAD in pair-b is therefore still the "broken loom.yaml" commit, and `git revert --no-edit HEAD` hits the right commit on a clean tree. Correct.
   - `RequireOutcome` uses `t.Errorf`, not `Fatal` (`shedfake.go:533-540`). After a wrong outcome the revert still runs and the failed step ends the flow. Correct.
   - Wrong-reason guard: if the broken file were not hit, the walk would succeed and write the stamp, and `requireNoStamp` catches that. Correct.
4. **Step "stale stamp reconciles before the clean check".**
   - The board is clean when `git rm` runs: step 2's hub-wide write committed, or was restored on failure.
   - `boardengine.SpawnSync` returns nil without spawning in a test binary (`spawn.go:38-40`), so no background pusher races the `git rm`/`commit`.
   - The stamp is absent and `configAwaitsWalk` is true, so the walk runs, reseeds and commits `lenses.yaml`. pair-b now parses, so nothing is skipped and the stamp is written. Both assertions are reachable and meaningful. Correct.
5. **Step "all preconditions pass".**
   - The stamp is now current and `configAwaitsWalk` is false (`walk.go:53-55`), so the reconcile returns at once and `Check` runs on the prime, which the earlier walks left clean.
   - The old flow also ran this check on a hub whose reconcile had already happened, so the outcome mapping checked is unchanged. Correct.
6. **Step "broken precondition maps to Stuck…".**
   - With an untracked file, the reconcile is skipped (fresh stamp) and `Check` reports `worktree-clean`, giving `Stuck` with the reason.
   - After `os.Remove`, `Call` gives `Done`. This matches the deleted step's path exactly. Correct.
7. **Step loop.** `if !t.Run(...) { return }` ends the flow on the first failed step, as the scope asks. Correct.
8. **Dropped cancelled-context step.**
   - On a real hub, `entryErr` returns before `reconcileHub` and `Check` (`preflight.go:234-236`).
   - `TestCall_CancelledAtEntryReturnsErrorNotStuck` makes the same two assertions on the same entry branch (`preflight_test.go:62-68`).
   - Even if `entryErr` broke, both versions would still see an error from `cancelErr` after the reconcile. The hub version pinned nothing the temp-dir version misses. Correct.

**Findings:** none. I found no wrong result, swallowed error or state left inconsistent on a failure path in the changed code.

**Tool calls**
- `grep` of `gitkit.CommitFile`, `MustRun`, `Git` and `shedfake.RequireOutcome`: my context did not show whether `RequireOutcome` fatals, which decides whether the revert runs after a failure, or what `CommitFile` commits.
- `grep` of `boardengine.SpawnSync`: I needed to know whether step 2's reconcile starts a detached board pusher that could race step 3's `git rm`/`commit` on the board.

I created no throwaway repository.
