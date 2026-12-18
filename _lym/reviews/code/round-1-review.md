---
verdict: APPROVED
---

Range: `git diff 0dbcebed4928c643bc59e939c0ba6cb07f2d68e9..HEAD`, one commit, 623d3faf, touching `internal/gitrepo/doc.go`, `gogit.go` and `reportreads_integration_test.go`.
Measured against the board entry under `## Goal` in `_lym/discussion/decision-record.md`, which has no `Added after Discussion` entries and no rulings.

No finding survived consolidation.
The three lenses (code-correctness, code-affected-set, code-scope) raised none, and the handler's holistic pass raised none.

## Focus entries, each reached

- **Root cause versus one cause.**
  go-git's `walkReferencesTree` lists `refs/` through `d.fs.ReadDir` and reads every non-directory as a ref.
  `readReferenceFrom` returns `ErrEmptyRefFile` on a zero-length file.
  git writes a ref by renaming `<ref>.lock` over it, so a real loose ref is never empty while git writes it.
  The only empty file another git process leaves under `refs/` is its lock file.
  The other writer that leaves a real ref empty is go-git's in-place truncate (`checkReferenceAndTruncate`), and no production code in `internal` or `cmd` writes a ref through go-git.
  The `Root-Cause:` trailer names the defect the diff removes.
  The Idea's retry or `for-each-ref` is phrased as a suggestion.
  The fix meets the Goal's outcome by another way, and `_lym/landing/summary.md` gives the reason.
  No PATTERN entry forbids either way, so no `Pattern-Departure:` trailer is due.
- **ReadDir filter.**
  `dotgit` builds the path with the osfs `Join` (`filepath.Join`), so it arrives clean; `filepath.ToSlash` covers Windows separators.
  `refsx` does not match the prefix.
  Filtering in place with `entries[:0]` is safe because osfs returns a fresh slice that nothing else holds.
  Embedding keeps every `billy.Filesystem` method.
  `RepositoryFilesystem` implements neither `billy.Chmod` nor `Capable`, so go-git's one type assertion (`writers_unix.go:11`) behaves as before.
  In a linked worktree the wrapper sits above the common-dir routing and filters both stores.
- **Reach.**
  `openGoGitWithUnvalidatedBranchConfig` is gitrepo's only go-git open, and no other package imports go-git.
  `Refs`, and with it `BranchRefs`, `TagRefs`, `BranchNames` and the blob reads' tips, all walk through the wrapped filesystem.
  `Ref(name)` reads by path, so lock files cannot reach it.
  packed-refs and its lock sit outside `refs/`.
- **Test.**
  Without the fix, the empty `z.lock` fails `BranchRefs`, and `side.lock` adds a fifth branch that trips the length check.
  The test therefore fails on the old code through both lock files.
  `t.Cleanup` runs at the end of the step's `t.Run`, and Go 1.26 binds `path` per iteration.
  The case is folded into the existing BranchRefs step, as the test-economy rule asks.
- **Comments.**
  git's loose-ref iteration skips names ending in `.lock`, and `git check-ref-format` refuses a component that ends in `.lock`.
  The claims in `doc.go`, the `gogit.go` header and the doc comments agree with each other and with go-git's code.
  `refsDir` and `lockFileSuffix` are the package's only constants for these strings.
- **Scope and commit message.**
  Every hunk traces to the Goal or is forced by the fix.
  The summary's `two-way` door holds: the diff changes no record format, setting meaning or outward push.
  Its `gitrepo` blast radius covers what the diff can break.

## Rejected

- None.
