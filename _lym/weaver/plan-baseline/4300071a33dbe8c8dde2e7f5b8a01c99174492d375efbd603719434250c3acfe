# Card 4 — gitrepo-tented-merge-tree

**Create:**
- `plan:internal/gitrepo_test#TestMergeTree_InsideATentLeavesTheStoreUnchanged` -> `func TestMergeTree_InsideATentLeavesTheStoreUnchanged(t *testing.T)`

**Edit:**
- `internal/gitrepo#Repo.MergeTree`

**Uses:**
- `internal/gitrepo#Repo.runCheckedEnv`
- `internal/tenting#InsideEnv`
- `internal/gitrepo/doc.go`

**Intent:**
D10: `git merge-tree --write-tree` writes the trees it computes into the object store, and inside a tent the code store's objects lose their write grant once D8 lands.
Inside a tent (`tenting.Inside()`), `MergeTree` runs against a private object directory made with `lymtemp.MkdirTemp`, under the process's run directory in the session's TMPDIR, removed when the call returns.
It passes `GIT_OBJECT_DIRECTORY=<private dir>` and `GIT_ALTERNATE_OBJECT_DIRECTORIES=<the checkout's common dir>/objects` through `runCheckedEnv` in one call;
`gitexec`'s child environment drops only `GIT_DIR`, `GIT_WORK_TREE` and `GIT_OPTIONAL_LOCKS` and appends these after, so both reach git.
Outside a tent it runs as today.
Every caller compares only the answered tree's SHA or the clean flag (`websterengine`'s `reconcileReportHead` path at `internal/websterengine/gitwrap.go`, `fabricengine`'s `parenttips.go` holds-work and conflict tests, `landingchain.go` and `destroy.go`'s `mergeChangesNothing`), so a tree that lands only in the private directory changes no answer.
The method's doc comment states the tent branch.

`TestMergeTree_InsideATentLeavesTheStoreUnchanged`, tier1, sets `LYM_TENTED` with `t.Setenv`, so it does not run in parallel.
It merges two diverged commits of a scratch repository, asserts a valid tree SHA with clean true, and asserts the list of files under the common dir's `objects` is the same before and after.
It adds nothing to a tier0 run.

**ImpactSummary:** One method gains a tent branch; its callers in websterengine, fabricengine and destroy.go read only the SHA and the clean flag, so none changes.

**Commit:** 4: Write a tented merge-tree's trees into a private object directory
