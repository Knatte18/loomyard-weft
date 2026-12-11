# Card 1 — chain-committer-identity

**Edit:**
- `internal/gitrepo#ChainCommit`
- `internal/gitrepo#chainFieldCount`
- `internal/gitrepo#Repo.FirstParentChain`
- `internal/fabriccore#ChainCommit`
- `internal/gitrepo_test#TestFirstParentReads`

**Create:**
- `plan:internal/gitrepo_test#commitApart` -> `func commitApart(t *testing.T, dir, message string, authored, committed time.Time)`

**Extends:**
- `internal/gitrepo/doc.go`

**Uses:**
- `internal/fabricengine#firstParentChain`

**Intent:** Give the first-parent chain read the committer's name and email, the full commit identity D2 and D3 need.
A folded commit takes its group's last commit's committer, and D3's check compares the committers of every rebuilt commit after the cutoff.

Add the fields `CommitterName` and `CommitterEmail`, in that order after `Authored`, to both `gitrepo.ChainCommit` and `fabriccore.ChainCommit`.
The two structs keep the same fields in the same order, because `internal/fabricengine#firstParentChain` converts one to the other with a type conversion, `fabriccore.ChainCommit(commit)`.
That function needs no change once both structs match.

`Repo.FirstParentChain` asks git for `%cn` and `%ce` after `%ae`, and `chainFieldCount` becomes 9; the message stays the last field, since only it may hold the unit separator.
The doc comment of `gitrepo.ChainCommit` names the committer; `gitrepo/doc.go`'s list of git-backed reads names the committer identity in the first-parent chain read.

`fabriccore#twins` keeps comparing tree, message, author and dates only: the realign verdict's twin rule is not changed here.

Test: `TestFirstParentReads` (tier1) reads each commit's identity with `git show -s --format=%an|%ae|%at|%ct` and compares it with the read chain.
Extend that format with `%cn|%ce` and the comparison with `CommitterName` and `CommitterEmail`, so a read that drops the committer fails.
Its commit m1, the one the test compares, is made with the new helper `commitApart`, which commits everything staged under message with the author and committer names, emails and dates set apart through the `GIT_AUTHOR_*` and `GIT_COMMITTER_*` environment, the author at authored and the committer at committed.
So a read that copies the author into the committer fields also fails.

**ImpactSummary:** Two parallel structs gain two fields and one git format gains two fields; the only conversion site, `firstParentChain`, compiles unchanged and no caller builds the structs positionally.

**Commit:** 1: Read the committer's name and email in the first-parent chain
