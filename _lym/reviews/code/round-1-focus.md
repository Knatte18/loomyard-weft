---
round: 1
focus:
  - "internal/gitrepo/firstparentreads.go: does each of the three git reads parse its output correctly whatever the user, repository or environment git config adds or changes (log decorations, signature display, output encoding, replace refs, shallow history), and given any trimming or other handling runChecked applies to stdout?"
  - "FirstParentPathCommits against the go-git walk it replaces: do merges, deletions, mode-only changes, a non-ASCII or special-character anchor path and git's default history simplification yield the commit set that AnchoredFileFirstParentHistory and its callers rely on, with a position found for every returned SHA?"
  - "FirstParentMessagesContaining feeding TrailerCommits: does the grep-then-parse path return the same commits, values, code heads and order as parsing every first-parent commit did, for every key a caller passes and every message shape parseTrailerValue accepts?"
  - "recordHistory's uncut history is now the first-parent history, not the file-filtered log over all of it: can a merge on the records branch (merge-parent, adopt, sync) now hide a committed record version the dropped-entry check must hold, or admit one it must not? Judge against the board entry, which asks for a faster walk."
  - "Callers and references across the repository: is anything left naming CommittedAnchoredFileHistory or describing the old walk (doc comments, specs, docs, pattern files), and does any other go-git walk remain on the paths the board entry names (discussion rows, Darn-Write's guard, decision add)?"
  - "pattern/PATTERN-gitrepo-client-boundary.md and internal/gitrepo/doc.go: does the new rule text agree with the other statements of the git-versus-go-git boundary and with every pinned CLI-bound method?"
  - "Scope: does the board entry license the sessionname_test.go change and the added PATTERN bullet?"
  - "Commit trailers and tests: does the board entry ask to fix a bug in the rubric's sense, making a Root-Cause trailer due? Is the removed CommittedAnchoredFileHistory coverage and the rewritten TestRecordHistoryCut assertion still held no looser, in particular where a cut result equals the whole history?"
  - "_lym/landing/summary.md: check its claims of unchanged results and of speed (before and after figures, same set-up) and its Merge danger door and blast radius against everything that calls the two switched fabricengine reads."
---

Seed pass over the review range; no round has been judged yet.
