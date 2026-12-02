---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: checkedOutBranch reads HEAD through SymbolicRef when dotgit reports ErrRefStorage, and refuseUncheckedOutWarpClone lists origin's branches through ForEachRef in that case, the fallback readLocalRefs uses.
  - id: F2
    status: resolved
    answer: ClassifyRewrite takes a relation callback called once per earlier value, and reflog.go passes a closure over one AheadBehind read.
  - id: F3
    status: resolved
    answer: TestGitReads adds a detached linked worktree and a removed one, and the Branches subtest expects Detached and Prunable on them.
  - id: F4
    status: resolved
    answer: TestGitReads/Commits adds TipRefs and IgnoreMissing rows over a commit only the extra branch holds, and IndexAndFiles adds a CollapseDirs row.
  - id: F5
    status: resolved
    answer: The pinned sentence now stands after both bullets, and the Rule line names runChecked and its kin and the bullets that run git.
  - id: F6
    status: resolved
    answer: The Tests section now says no engine test fed the removed parsers, which the base tree and the diff stat bear out.
---

Round 2 checked each fix of round 1 in the code as it now stands.
It found no new defect on a changed hunk.

`lym gate test --tier 1 ./internal/gitrepo -- -run 'TestGitReads|TestAheadBehind'` passed all 19 tests.
That includes the new detached, prunable, TipRefs, IgnoreMissing and CollapseDirs rows.

## Rejected

- `internal/fabricengine/clone.go#refuseUncheckedOutWarpClone` still judges HEAD through the go-git `CurrentSHA`.
  On a reftable clone `.git/HEAD` reads `ref: refs/heads/.invalid`, as a throwaway clone under `.scratch/` showed.
  So that read reports an unborn HEAD, and the fallback listing then makes the check refuse.
  The base tree has the same unchanged `CurrentSHA` line and also listed the remote branches through git, so it refused the same way.
  This is no regression from the diff, and an incremental round raises no non-blocking finding.
- `internal/gitrepo/gitreads_integration_test.go#TestGitReads` never calls `ReadCommitObject`, and the change description's list of new reads leaves it out.
  So the claim that the broad test "reads it through every new method" holds only for the methods that list names.
  This is a LOW wording and coverage gap, outside what an incremental round may raise.

## Focus departures

None.
The four focus items were settled as follows.

1. `checkedOutBranch` and `refuseUncheckedOutWarpClone` call `refStorageIsNotFiles`, which tests `dotgit.ListWorktrees` against `dotgit.ErrRefStorage`.
   That is the same test `readLocalRefs` makes.
   `ListWorktrees` checks `extensions.refStorage` right after it reads the config, before it reads any ref, so a reftable repository reports `ErrRefStorage` first.
   On reftable, `git symbolic-ref HEAD` names the real branch, and on a detached HEAD it exits 128.
   The code reads that error as detached and gives the existing detached refusal.
   `for-each-ref refs/remotes/origin/` lists the remote branches with `origin/HEAD`, which the code skips by name.
   On files storage both functions keep the go-git reads, which answer as the base's git reads did.
2. `ClassifyRewrite` calls `relation(value, originHead)` once per earlier value.
   Its `aInB` and `bInA` stand where the two `isAncestor` calls stood.
   `classifyRewrite` builds `relation` from one `AheadBehind`: `Ahead == 0` and `Behind == 0`.
   Values equal to origin's head are removed before the loop, so the ancestor-or-equal reading matches.
   A missing commit was an error from `IsAncestor` too, so the error path is unchanged.
   `isAncestor` remains only for the dropped-commit check against `localTip`, which is a different pair.
   So the change description's claim that such pairs are asked once holds at this site.
3. The worktree parser's `Detached` and `Prunable` labels, `CountCommits` with `TipRefs` and with `IgnoreMissing`, and `Files` with `CollapseDirs` each have a row.
   Each row fails if its option is broken: the unknown hidden SHA errors without `--ignore-missing`, and the extra branch's commit counts only through `TipRefs`.
4. The Rule line and the bullets of `PATTERN-gitrepo-client-boundary` agree.
   The Tests section's claims are borne out: the diff stat holds the two new gitrepo test files, changes no engine test file, and changes the core tests to typed rows.
   At the base, no test named a removed parser.
