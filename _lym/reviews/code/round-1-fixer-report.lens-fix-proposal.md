```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F2, F5, F6, F8, F9, F10), looking for a concrete case where each is wrong.

1. **LOW, F5.** `internal/gitrepo/remote.go`, the new `if errors.Is(err, git.ErrUnknownExtension) { return r.Config(key) }` in `LocalConfig`.
   - **Summary:** the fallback silently widens what the read covers.
   - **Evidence:** the doc comment says global and system config are not read. `Repo.Config` (refscan.go:204-206) reads "every config file that applies to the checkout". On a repository whose `extensions.refStorage` is not files, a `branch.<name>.remote` or `remote.<name>.url` set in the user's global config now reads as set. On a files repository the same key reads as unset. The new doc line "read through git instead" does not say this.
   - **Coverage:** no test drives the fallback.
   - **Why this level:** the keys are repository-local in practice, so I rate it LOW.

2. **LOW, F2.** `internal/fabricengine/remove.go`, `readRecordsTip`, local-mode branch.
   - **Summary:** the tip read no longer fails when the branch is missing.
   - **Evidence:** the old `RefSHA` returned an error (`read the sibling branch tip`) when `refs/heads/<weftBranch>` was absent, and `reader.branchTip` returns `""` with no error. This site only runs when `facts.Pair.SiblingBranch` is true. If the branch vanished between the pair read and this read, `RecordsTip` is now `""` and the rule continues. Previously the removal stopped with an error.
   - **Why this level:** nothing is lost, because an absent branch has nothing to archive. The change from "stop" to "continue" is a behaviour change that the proposed fix and its commit message do not mention.

3. **No finding on the rest.**
   - **F6:** I checked a lone `*fieldReadError`, two failing fields in one read, and one failing field whose own error joins two. In each case `errorParts` flattens one level and `onlyFieldReadErrors` still sees every part. `joinReadFailures` returns a flat join.
   - **F10:** `branch.x.` is refused. `branch.a..remote` (a branch name ending in a dot) still reads, since its last dot is not at the end.
   - **F8 and F9:** these are text-only and match the code (`pushclassified.go` reads every side's remote, per the review).
   - **F2 callers:** every changed signature has only the call sites I read (`readCommitted`, `readRecordsTip`, `readNextPair`, `readTarget`, `readBranches`, `targetWeftTip`, `refuseTargetAnchorChange`, `localOrFetchedBranchTip`, `reconcileWarpBinding`). The tier1 gate over `fabricengine`, `gitrepo` and `cmd/lym` passes.

Throwaway repositories created: none.

Tool calls: none. My context already held every file and diff I needed.
