# Card 3 — history-rewrite-writes

**Create:**
- `plan:internal/gitrepo#Repo.ImportChain` -> `func (r *Repo) ImportChain(from string, commits []ChainCommit) ([]string, error)`
- `plan:internal/gitrepo#Repo.ExpireUnreachableReflog` -> `func (r *Repo) ExpireUnreachableReflog(ref string) error`
- `plan:internal/gitrepo#importScratchRef` -> `const importScratchRef = "refs/gitrepo-import/scratch"`
- `plan:internal/gitrepo_test#TestHistoryRewrites` -> `func TestHistoryRewrites(t *testing.T)`
- `internal/gitrepo/historywrites_integration_test.go`

**Edit:**
- `cmd/lym#gitrepoPinnedRunBoundMethods`

**Extends:**
- `internal/gitrepo/doc.go`

**Uses:**
- `internal/gitrepo#ChainCommit`
- `internal/gitrepo#Repo.FirstParentChain`
- `internal/gitrepo_test#newRepo`
- `internal/gitrepo_test#writeFile`
- `internal/gitrepo_test#commitAll`
- `plan:internal/gitrepo_test#commitApart`
- `internal/gitrepo_test#resolveRevOrFatal`

**After:**
- `1-chain-committer-identity`

**Intent:** Add the two git writes the squash and its cleanup need, in a new `internal/gitrepo/historywrites.go`, run through the package's checked runners like every other git call (PATTERN-gitrepo-client-boundary).

`ImportChain` writes commits as one `git fast-import --quiet --force --done` stream, fed on stdin through `runCheckedStdin`, and returns the new commits' SHAs in order.
- Each commit is `commit <importScratchRef>`, a `mark`, `author` and `committer` lines with the commit's name, email and Unix date at `+0000`, `data` with the message's byte length, `from` the previous commit (`from` for the first commit, none when `from` is empty, which makes it a root), and `M 040000 <tree> ""` as its only file command, which gives the commit that tree unchanged.
- After each commit the stream asks `get-mark` for it; fast-import prints each SHA on stdout, which the method reads back in order.
- The stream ends with `done`.
  The method deletes `importScratchRef` with `update-ref -d` on every return path once the stream ran, a failed stream or an unreadable mark included, so no partial rebuild stays reachable and no working tree, index or other ref is touched.
- `from` and every tree must be valid hex object names, else `ErrInvalidSHA` before any spawn.
- A name or email holding `<`, `>` or a newline is a fail-loud invariant guard, since fast-import cannot carry it: the one caller passes a chain git itself wrote, whose identities never hold one, so no input reaches it and no test does.
- The same inputs give the same SHAs, since the commits hold the same tree, parents, identities, dates and message.

`ExpireUnreachableReflog` runs `git reflog expire --expire=never --expire-unreachable=now <ref>`.
It drops only the entries the ref's current tip no longer reaches, and for `HEAD` those no ref reaches; it prunes no object.

Both methods join `gitrepoPinnedRunBoundMethods` in `cmd/lym/gitrepoboundary_test.go`, as `"ImportChain"` and `"ExpireUnreachableReflog"`; neither adds a raw `r.run(` site, so `checkedcall_test.go`'s count stays.
`gitrepo/doc.go`'s `# Two backends` paragraph on what runs the git CLI gains the fast-import chain writer and the reflog expiry.

Test: `TestHistoryRewrites` in the new `internal/gitrepo/historywrites_integration_test.go`, which is tier1, with two subtests over a repository from `newRepo`:
- `ImportChainReusesEachTreeAndIdentityAndLeavesNoRef`: three commits, each writing its own file content through `writeFile` and made with `commitApart` so author and committer differ in name, email and date, are read with `FirstParentChain` and re-written by `ImportChain` from an empty `from`.
  Distinct trees and identities make a stream that writes one commit's tree for another, or swaps the author and committer lines, fail.
  Reading the returned tip back gives the same trees, messages, authors, committers and dates in order; a second call with the same input returns the same SHAs;
  and `git for-each-ref` lists no ref under `refs/gitrepo-import/`.
- `ExpireUnreachableReflogDropsOnlyWhatTheTipNoLongerReaches`: a branch moved from a second commit back to its first holds the second in its reflog;
  after the expiry `git reflog show` of the branch no longer lists the second commit and still lists the first.

**ImpactSummary:** Two new Repo methods and one boundary-test row; no existing gitrepo method or caller changes.

**Commit:** 3: Write a commit chain by fast-import and expire unreachable reflog entries
