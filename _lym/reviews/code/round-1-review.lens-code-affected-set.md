```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens.

**List: change → affected set → covered or not**

1. **`Push`, `PushCoalesced`, `pushWithRebaseRetry`, `ErrPullRebaseFailed`, `abortedRebaseError` deleted.**
   - No caller is left in Go code. The remaining `.Push(` hits are `Bolt.Push`, a different method.
   - Prose in `doc.go`, the `push.go` comments, `bolt.go`, `index.go` and `gitrepoboundary_test.go` is rewritten. Covered.
   - `reset.go:75` names git's own behaviour, so it still holds.
   - `rebaseRetryTriggers` in `push.go` is **not covered**, see finding 1.
2. **`PushLockPath` stays, and no gitrepo method takes the lock any more.**
   - Its three users are `boltpushretry.go:30`, `bolt.go:429` and `originreconcilemoves.go:65`. Each takes the lock itself, so "Every push method leaves the lock to its caller" is true.
   - The reason given in `bolt.go:352` matches `retryBoltPush`, which releases the write lock before `PushRebaseFree`.
   - `PATTERN-lym-files.md:218` still holds, and `internal/lock/tracked_test.go:162` names only the file. Covered.
3. **`pushSleep` deleted, nil sleep passed.** `PushWithRetry` documents and handles nil. Covered.
4. **`indexBuilds` and `reindexCount` deleted.** No reader is left. Covered.
5. **Tests and test files deleted or folded.**
   - `PATTERN-single-repo-hub.md:22` and `PATTERN-gitrepo-client-boundary.md:81-82` name tests and steps that still exist.
   - No current doc or rule file names a deleted test file. The `pushlock_test.go` and `worktree_test.go` hits are other packages' own files.
   - `docs/benchmarks/test-redundancy.md` lists deleted tests, but it is a generated report of one run and was already out of date. `docs/research/**` is historical. Neither needs an edit.
   - The `TestReportReads` mention in `internal/reportengine/landings_test.go:562` means that package's own test.
6. **Test helpers moved to `fixtures_test.go`.** Every removed helper name is unused in the package. The `containsString` and `readFile` hits are other packages' own. Covered.
7. **Overview, `PATTERN.md` index and stencils.** `docs/overview.md:442` and `:702` and `PATTERN.md:34` describe nothing the diff removed. No stencil describes the deleted push. Covered.
8. **Commit messages and trailers.** Three `Loosened-Check:` trailers. `TestPush` and the repack test match the diff. `TestGoGit_StandaloneRepo` is **partly covered**, see finding 2.

**Findings**

1. **LOW, `consistency`, `internal/gitrepo/push.go:55-56`**
   - Summary: `rebaseRetryTriggers` keeps the name of the rebase retry this diff deletes.
   - Its only remaining use is `push.go:244`, which picks the rejection line in `mapPlainPushError`. At the base commit it also gated the rebase, at base `push.go:107`.
   - Its comment says the substrings "mean the remote has commits this checkout lacks". `ErrPushRejected`'s doc at `push.go:29-31` says "A rejection alone does not show that origin holds commits the branch lacks".
   - Fix: rename it for what it now does, such as `pushRejectionTriggers`, and say the substrings mark a rejected push.
   - Evidence: `internal/gitrepo/push.go:29-31`, `:55-56`, `:244`.

2. **LOW, `consistency`, commit `7e375bf34`, `Loosened-Check: TestGoGit_StandaloneRepo` (`internal/gitrepo/gogit_test.go`)**
   - Summary: the trailer's reason does not cover every step removed from the test.
   - It says "the index and rebuild counts and the cache steps are gone — the counters were written by production code and read only by these assertions".
   - The diff also removes the concurrent-callers step and the idle-store step. The idle-store step polled a ref at half the idle time, so the counter reason does not explain it.
   - `_lym/landing/summary.md` does not list either step among its dropped steps.
   - Fix: name both steps and their reason in the change description. The commit cannot be amended here.
   - Evidence: the `gogit_test.go` hunk of the diff, the trailer text, and `_lym/landing/summary.md`. I took the step contents from the inherited notes and did not re-read the hunk.

**Tool calls**

1. Searched for every removed function name across the repository. My context had only the production names checked.
2. Searched for text describing a rebasing or coalesced push. My context had no repository-wide prose search.
3. Listed changed files, mentions of deleted test files, and full commit messages. Deleted file names had not been searched.
4. Read the saved output of call 1, which was cut off, and searched docs, patterns and the engine for push-lock and rebase text. Call 2 was cut at 90 lines.
5. Read the remaining "rebas" text in the fabric packages and `tryRecordsLocks`. That caller's body was missing from my context.
6. Read the uses of `rebaseRetryTriggers` now and at base, and the overview and `PATTERN.md` lines on gitrepo. Call 4 surfaced the name.

I created no throwaway repository.
