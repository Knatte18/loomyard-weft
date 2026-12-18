```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, list what calls, reads, asserts or describes it, and check whether the diff leaves any of it wrong.

**What each change reaches, and whether it is covered**

1. **The new `refsWithoutLockFiles` wrapper and its `ReadDir` filter** (`gogit.go:122`, `gogit.go:127-154`).
   - It is used at one site, `openGoGitWithUnvalidatedBranchConfig`, which is the only place gitrepo opens a go-git handle.
   - Every go-git ref listing in gitrepo runs through that handle via `readGoGit`:
     - `BranchRefs` (`historyreads.go:93`)
     - `TagRefs` (`historyreads.go:37`)
     - `BranchNames` (`refreads.go:147`)
     - the blob reads' branch and tag tips (`blobread.go:433`, `blobread.go:440`)
   - The other code that touches the storage filesystem is unaffected:
     - `worktree.go:88` opens `info/exclude` and `gogit.go:312` reads `config`; neither lists a directory under `refs`, so the filter does not touch them.
     - `packFingerprint` (`gogit.go:406`) lists through the shared object store's root, not the wrapper.
     - `sharedObjectStore` builds its object storage from `dotgit.New(root)`, also outside the wrapper.
   - Wrapping the filesystem hides no interface go-git relies on. go-git's only type assertion on it is `billy.Chmod` (`dotgit/writers_unix.go:11`), which `dotgit.RepositoryFilesystem` does not implement either. Production code never asserts its concrete type.
   - Covered.
2. **The ref listing's new behaviour: no `.lock` file reaches it.**
   - It is asserted by `TestReportReads`'s BranchRefs step (`reportreads_integration_test.go:139-158`).
   - No other test, fixture or doc relies on a lock file being listed. A grep for `ErrEmptyRefFile` and `ref file is empty` finds nothing in gitrepo code or docs that the change makes wrong.
   - `parity_test.go` holds no BranchRefs or TagRefs row.
   - Covered.
3. **Docs and rule documents.**
   - `doc.go` gains a bullet, and the `gogit.go` file header and the `openGoGitWithUnvalidatedBranchConfig` doc each gain a sentence. All three agree.
   - The `PATTERN-gitrepo-client-boundary` background describes `readGoGit` and the object store, not how loose refs are listed, so nothing there goes stale.
   - `PATTERN-sole-parsers` covers only plan and record formats, not git's ref files.
   - `cmd/lym/gitrepoboundary_test.go` pins gitrepo's methods. The diff adds none, so the pin is unaffected.
   - The round declares no PATTERN changes, and the diff edits neither `PATTERN.md` nor `pattern/`.
   - Covered.
4. **Commit message.**
   - The record's Idea suggests a retry or `git for-each-ref`; the commit takes a third way.
   - That is an idea, not a decision, and no PATTERN entry forbids a go-git read. `PATTERN-gitrepo-client-boundary` allows either git or go-git for a ref listing. So no `Pattern-Departure:` trailer is due.
   - The `Root-Cause:` trailer names the defect the diff removes: go-git's loose-ref walk reading lock files as refs.
   - Covered.
5. **Stencils.** The diff changes none, so the stencil-wording check does not apply.

**Findings:** none.

**Tool calls:**
1. Grepped gitrepo, `pattern/`, `PATTERN.md` and `docs/` for `ErrEmptyRefFile`, `ref file is empty` and lock-file wording, and read `PATTERN-sole-parsers` for ref parsing: the manifest held neither the docs nor that background.
2. Grepped gitrepo for go-git ref iterations and `ReadDir` callers: the manifest held only `BranchRefs` and the go-git internals.
3. Read `BranchNames` (`refreads.go:135-165`), the lock mentions in `ownbranch.go` and `docs/overview.md`, and the BranchRefs and TagRefs rows of `parity_test.go`: the second call surfaced `refreads.go:147`, which the manifest lacked.

I created no throwaway repositories.
