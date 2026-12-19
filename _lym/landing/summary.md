# Cut git processes in hub template copies and the git layer

Many test packages spend much of their time starting git processes, both from the hub fixtures and from the production code.
This change cuts calls in the two shared places, so every package that builds hubs or goes through `gitrepo` benefits.
No caller in `internal/boardengine`, `internal/landingshed` or `internal/runpusher` changes.

**Hub template copies (`internal/hubforge`).**
A copy now runs one git process, the amend of the board's HEAD, in place of the amend and a force-push.
File writes replace what the push wrote.
The loose objects and the upstream ref go into the copy's records bare.
The tracking ref and the push reflog entry that the Bolt rewrite check reads go into the board's common git directory.
This relies on the template being packed at build time and on the board's branch ref being loose after the amend.

**Git layer (`internal/gitrepo`, `internal/gitexec`, `internal/fabricengine`).** These reach production verbs too.

- `IsAncestor`, `CommitsNotIn` and `FirstParentsNotIn` answer equal full SHAs without git, after checking the commit exists.
- `HasUnpushed` and `HasUnpulled` answer false without git when HEAD and the upstream resolve to one commit.
- `MergeHeadPresent` reads the `MERGE_HEAD` file.
- `StageAndCommit` commits first and checks the index only when the commit fails.
- `ConfigEntries` reads in process through the new `gitexec.RepositoryConfig`, and asks git where that read cannot answer.
- `Fetch` runs one `git fetch --prune origin` where that matches the fetch plus prune, and otherwise keeps both.
- Fabric writes `gc.auto` and `maintenance.auto` only where a store's own config lacks the value.

The test of the built binary's fabric verbs now kills any board pusher a verb leaves running.

## To check

- No before and after git-call counts were recorded.
  Compare the `package_costs` row of `lym gate report` if the size of the saving matters.
- The pair builds in `internal/battencli`'s flows are not restructured;
  they gain only what the cheaper template copies and git layer give.

## Merge danger

**Door:** two-way
**Blast radius:** gitrepo
