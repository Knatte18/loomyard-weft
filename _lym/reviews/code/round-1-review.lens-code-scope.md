```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions that ask for them (lens code-scope). The answer key is the board entry under `## Goal`, plus the record's two added entries.

**Per change**

| Change | Traces to |
|---|---|
| `localwrites_integration_test.go`, `merge_integration_test.go` rewritten as `TestLocalWrites`; commit, stage, reset, cherry-pick, merge-tree and history-write files deleted | Goal: Local writes flow |
| `push_integration_test.go` (`TestPushAndFetch`); push, delete, fetch, pull, round, retry and tag files deleted | Goal: Push and fetch flow |
| `remoterefslock_integration_test.go` rewritten as `TestRemoteRefsLock` | Goal: Remote-refs lock flow |
| `invalidargs_test.go`, 11 new rows | Goal: tier0 table of invalid arguments. The rows no old test held trace to the board's addition 2, a refusal judged once per verb |
| `UpdateRemoteBranchLeased` added to the auth-refusal step | Same board addition 2 |
| `TestHoldRemoteRefs_…` moved to `remoterefsgate_integration_test.go`, name and body kept | Goal: keeps its name. The split is forced by rewriting its old file as the flow |
| `TestUpstreamSHA`, `TestRemoteFetchRefspecs` moved to `upstream_integration_test.go`, unchanged | Forced: their old per-operation files go, and the names must stay |
| `fixtures_test.go`: `newBranch` in, three helpers out | Forced by the flows |
| Two comments in `pull.go` | Forced: they named deleted test files |
| `Files()` directory and glob reads in the staging step (second commit) | Forced: they replace the rows of the deleted `TestMergePrimitives` |

No change is unrequested scope. No `Pattern-Departure:` trailer exists, and none is needed.

**Per decision**

| Decision | Built by |
|---|---|
| Local writes, with its W and G rows | Built: staged and mid-merge commits, dirty cherry-pick, reset that keeps dirty files, reflog expiry, several merge heads |
| Push and fetch, with its W and P rows | Built, except the empty lease on deletions (finding 1): all six destination rows, same tail, stale leases, failed round ref, diverged pull, local tags kept |
| Remote-refs lock flow | Built |
| Table of invalid arguments | Built, with the gap in finding 1 |
| Rest of the Goes list | Nothing left to build: those tests were already gone at the base |
| `TestHoldRemoteRefs_…` keeps its name | Built |
| Six flows stand, unkept per-operation files gone | Built. Reads, Parity and Tree stream already stood |
| No production symbol exported | Holds: production changes are comments only |
| Added entry: approval and the wait for the fault study | Nothing to build. Its result reached the board body as two additions to D2 |
| Added entry: ten parts | Nothing to build here |

The remaining U row (which worktree has a branch checked out) and G row (the real tree) sit in flows this diff leaves alone.

**Findings**

1. MEDIUM, class `scope`, `internal/gitrepo/invalidargs_test.go:59`
   - **Summary:** the empty lease on branch and tag deletion, a row D8 lists as one that must survive, is held by no test.
   - **Branch deletion:** the `DeleteRemoteBranchLeased` row passes only `abc` and `--help`, never `""`.
   - **Tag deletion:** `DeleteRemoteTagsLeased` has no refusal row at all. The flow gives every tag a valid `Expect` (`push_integration_test.go:302`, `:305`), so its own `ErrInvalidSHA` branch (`tagdelete.go:39`) is unreached.
   - **Why it matters:** the board's addition 2 judges a refusal once per verb, so `TestValidSHA`'s `Empty` row does not hold it for these two methods. The only empty-lease cases are on `UpdateRemoteBranchLeased` (`push_integration_test.go`, `leasedUpdates`).
   - **Limit:** the base had no such case for either deletion, so this is a listed row left unbuilt, not a check this diff removed.
   - **Fix:** add a `DeleteRemoteTagsLeased` row to the existing table, and drive both deletions with an empty lease there. No new test function is needed.

**Tool calls**
- One `git grep` and file read. It looked up the Goes-list tests and lease cases at the base and at HEAD, and `TestValidSHA`'s rows. My context held neither the unchanged base test files nor `keyvalidation_test.go`.

No throwaway repository was created.
