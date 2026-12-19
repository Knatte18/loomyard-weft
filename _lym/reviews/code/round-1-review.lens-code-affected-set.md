```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each output, behaviour or doc the diff changes, I listed what calls, reads, asserts or describes it, and checked whether the diff leaves it right.

**Per change, the set found:**

- **`IsAncestor`, `HasUnpushed`, `HasUnpulled` now answer in process (`ancestry.go`, `push.go`, `inprocess.go`).**
  - Callers: the fabricengine push and landing paths and `syncIsAncestor` in the rig. Covered: the result's contract is the same.
  - Pin list in `cmd/lym/gitrepoboundary_test.go:34,46,47`. Covered: that list holds methods that call a runner directly, and these still do.
  - Package doc `doc.go`. Covered: it is updated.
  - File header of `ancestry.go`. Covered: it is updated.
  - Comment at `internal/gitrepo/gogit_test.go:407` ("HasUnpushed is CLI-bound and carries no go-git parity case here for that reason"). Left stale (F2).
  - Background `pattern/PATTERN-gitrepo-client-boundary.md:17`, which says "a commit count" runs git. Left stale (F1).
- **`ForEachRef`, `RefTips`, `RefObject` (through `ForEachRef`), `BranchCheckouts`, `Reflog`, `VerifyCommit`, `HasCommit` now read in process (`refscan.go`, `refscan_inprocess.go`).**
  - Callers of `BranchCheckouts`: `fabricengine/cleanup.go:343` → `fabriccore/cleanup.go:184`, and `destroy.go:697`. Covered: both test only whether `WorktreePath` is empty, so a difference in which worktree path is named changes no decision.
  - Pin list, `cmd/lym/gitrepoboundary_test.go:75-87`. Covered.
  - File header of `refscan.go`. Covered: it is updated.
  - `doc.go`. Covered.
  - Background `PATTERN-gitrepo-client-boundary.md:17` ("a ref, config or worktree listing" runs git). Left stale (F1).
  - Benchmark tables in `docs/benchmarks/test-suite-weight.md`. Covered: a dated measurement report, exempt.
- **`ConflictedFiles` and the tracked `Files` listing read the index in process (`merge.go`, `treereads.go`).**
  - Callers: `fabricengine/merge.go:342,400`, `mergestateactive.go:27`, `destroy.go:2472`, `pathtracked.go:19`, `leftovers.go:73`, `destroy.go:2598`, `clone.go:657`, `originreconcilemoves.go:159`. Covered: same output contract.
    - `destroy.go:2598` passes a `literalMagic` pathspec, which falls back to git.
    - `clone.go:657` and `originreconcilemoves.go:159` ask for untracked files, which fall back to git.
  - Pin list, `gitrepoboundary_test.go:56,113`. Covered.
  - `doc.go`, which no longer says the index runs git. Covered.
- **Rig helpers `refAt`, `headBranch`, `syncIsAncestor`, `repoAt`, and `tip` in host-merge.**
  - Callers: every `refAt` site in the `broad*_test.go` files. Covered for shape.
  - The widened error fold is not my lens.
- **The test helper `writeFile` now makes parent directories (`gitrepo_test.go`).** Callers are existing gitrepo tests. Covered: the change is additive.
- **Rubric checks:**
  - Declared PATTERN changes: the directive declares none, so there is nothing to land.
  - `Pattern-Departure:` trailers: no commit in the range has one, so there is nothing to judge.
  - Stencil wording: no stencil changes.
  - Commit messages: the 86b8cb9 message has an imprecise clause (F3).

**Findings**

- **F1.** Severity MEDIUM, class consistency. Location: `pattern/PATTERN-gitrepo-client-boundary.md:16-18`.
  - Summary: the rule background still says a ref listing, a worktree listing and a commit count run git, because their answer is git's own listing. The diff moves `ForEachRef`, `RefTips`, `BranchCheckouts` and the `HasUnpushed`/`HasUnpulled` counts in process, and leaves the background unedited.
  - The same bullet already records the config listing's in-process exception, so the repository's practice is to record each such read there. The rubric's "repository's own rules" asks for the named doc to land in the same diff.
  - Evidence: `pattern/PATTERN-gitrepo-client-boundary.md:16-18` (bullet quoted in context); `internal/gitrepo/doc.go:164-168` in the diff states the new split.
- **F2.** Severity LOW, class consistency. Location: `internal/gitrepo/gogit_test.go:407`.
  - Summary: the comment "HasUnpushed is CLI-bound and carries no go-git parity case here for that reason" is now false. `HasUnpushed` answers in process through go-git when its history is short, so that comment's reason for having no parity case no longer holds.
  - Evidence: `internal/gitrepo/gogit_test.go:407`; `push.go` diff hunk at `HasUnpushed` (`headOutsideUpstreamInProcess(true)`).
- **F3.** Severity NIT, class consistency. Location: the message of commit 86b8cb90f.
  - Summary: the message puts "a bare repository" in the list of cases that ask git as before, for all six reads. In the code, only `BranchCheckouts` falls back to git for a bare repository: `readsInProcess` does not exclude one, so `ForEachRef`, `RefTips`, `Reflog`, `VerifyCommit` and `HasCommit` read a bare repository in process.
  - Evidence: `internal/gitrepo/inprocess.go` `readsInProcess` checks only `wrapped` and `extensions.refstorage`; `refscan_inprocess.go` `branchCheckoutsInProcess` falls back through `dotgit.ListWorktrees`, which refuses a bare repository (`dotgit/worktrees.go:66-67`).

**Tool calls**

1. `refscan.go:108-130`, `gogit_test.go:400-412`, and the pin list in `cmd/lym/gitrepoboundary_test.go`: the context lacked `RefObject`'s body, the parity comment, and the boundary-test pins.
2. A grep of `PATTERN.md`, `pattern/` and `docs/` for git-listing claims, plus `doc.go:1-30`: the context lacked the docs that describe the changed reads.
3. `cmd/lym/gitrepoboundary_test.go` header and lines 110-125: to learn what the pin list means for a method that now reads in process.
4. A grep of `fabriccore` for `WorktreePath`: one hop past `cleanup.go`, to see whether any caller depends on which worktree path `BranchCheckouts` names.

I created no throwaway repository.
