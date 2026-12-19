# Report which git commands six test packages run, and which can batch

Adds `docs/research/git-call-census.md`, with its entry in `docs/research/README.md`.
It counts the git processes that the fast, git-using tests of `loomcli`, `battencli`, `boardengine`, `fabricengine`,
`fabriccli` and `gatecli` start, by command, argument shape and calling function, split into fixture setup and code under test.

The six packages started 38,451 git processes.
The report ranks twelve changes to the production git layer and its callers that would save about 6,300 of them.
The largest drops the second `git fetch` that every fetch runs, at up to 1,500 processes.
A long-lived `git cat-file --batch` would serve little, since the busy reads ask about ancestry, refs, config and worktree state.
None of the proposals is implemented here, so the savings are counts from the trace, not measured results.

The one code change is in `internal/clihelp`: `Execute` and `ExecuteIn` given nil args now run the command with no arguments.
Cobra read a nil list as the process's own `os.Args`,
so in a test binary the flags that record the git trace failed such runs.
A new test pins this.

The calling functions were matched to argument shapes by reading the source, since git's trace carries no Go stack.
The git of three subtests of `TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod` is missing from the counts:
they reach cobra by another path and still failed under the trace flags.

## To check by hand

- `internal/clihelp/exec.go`: a production code change in an otherwise research-only diff.
  It is kept because the report's method depends on it, and no production caller passes nil args.
- `docs/research/git-call-census.md`, the proposals that keep an answer between reads:
  another process can make a kept answer stale.
  Check that the `HasUnpushed` proposal, keyed on the HEAD and upstream commits, is safe,
  as is keeping `CommitsNotIn`'s answer for a pair of commits.
- Same file, the commit-first proposal: it must stay limited to `StageAndCommit`,
  since committing first in `CommitEmpty` would commit a dirty index that it has to refuse.
- Same file, the busiest calls: check that each has either a proposed cheaper form or a sound reason for none.

## Merge danger

**Door:** two-way
**Blast radius:** clihelp
