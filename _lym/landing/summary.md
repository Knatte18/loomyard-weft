# Read the records history for the dropped-entry check through git

The check that a decision record dropped no entry (`recordHistory`, `internal/loomcli/projectrecord.go`) read the records branch's history in process through go-git, twice.
`TrailerCommits` decoded every first-parent commit to find replace trailers.
`CommittedAnchoredFileHistory` then ran go-git's file-filtered log, which diffs the whole tree of every commit.
On a records branch of 13 156 commits, `lym loom validate-discussion` took 37.6 s of wall time and 44.6 CPU-seconds (`docs/research/hub-services-cpu-profile.md`).
`lym loom step` runs the same check in the discussion rows and the writer's guard, and so does `lym loom decision add`.

## What changes

- `internal/gitrepo` gains three reads that run git instead of go-git:
  `FirstParentSHAs` (`git rev-list --first-parent`),
  `FirstParentPathCommits` (`git log --first-parent -- :(literal)<path>`)
  and `FirstParentMessagesContaining` (`git log --first-parent --fixed-strings --grep`).
  Each is pinned in `cmd/lym/gitrepoboundary_test.go`'s list of CLI-bound methods.
- `fabricengine.TrailerCommits` and `fabricengine.AnchoredFileFirstParentHistory` use them.
  Their results are unchanged: the same commits, values, positions and versions.
  Every other caller of the two, such as the drift seal lookups, `decision add`'s replace lookup and the weaver state history, gets the faster walk too.
- `recordHistory` reads the record's first-parent history once and cuts it at the newest replace, or returns it whole.
  `recordHistoryFrom` becomes a pure function of the trailers and the versions.
- `fabricengine.CommittedAnchoredFileHistory` is deleted, since the check was its only caller.
- `pattern/PATTERN-gitrepo-client-boundary.md` now says when a gitrepo local read runs git:
  where go-git lacks the mode, or where its walk grows with the history.

## Design decisions

- **Ask git rather than bound the walk.**
  Bounding go-git's walk at the run's first records commit needs a marker for that commit, which no record holds today.
  A bounded walk would also still pay a whole-tree diff per commit.
  On this records branch of 13 280 commits, the git calls the check now makes took 0.26 s (`git log --first-parent -- <record>`) and 0.11 s (`git log --first-parent --grep`).
  The verb's own time after the change was not measured.
- **The uncut history is now the first-parent history.**
  The old whole-history read was go-git's file-filtered log in committer-time order.
  That log compares each commit with the next one in time order, not with a parent.
  On a linear records branch both reads return the same versions.
  On a branch with merges, a version committed only on a merged side branch is no longer held to the record;
  the merge commit that brought it is held if it changed the record.
- **Literal pathspec.** The path walk passes `:(literal)`, so a record path is never read as a glob.

## Tests

- `TestFirstParentReads` (`internal/gitrepo`) drives the three reads over a main line that merges a side branch.
  It pins that the side commit never shows, that a merge, a deletion and a root commit count as changes,
  that a glob is matched literally, that the message match is case-sensitive, and that an invalid tip is refused.
- `TestRecordHistoryCut` now calls the pure `recordHistoryFrom` and tells a cut from the whole history by the result.
- The `CommittedAnchoredFileHistory` subtest of `TestCommittedAnchoredFile` goes with the function.
  `TestAnchoredFileFirstParentHistory`, `TestTrailerCommitsListsKeyCarriers` and `TestRecordHistory_CutsAtTheNewestReplace` keep covering the switched reads.

## Merge danger

**Door:** two-way
**Blast radius:** loom
