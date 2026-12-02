# Add `lym pr review` to check out a colleague's pull request in a pair

Reviewing a pull request someone else opened took four hand-run steps:
a fetch, `lym fabric add` (which forks and pushes a throwaway `<user>/<slug>` branch and its records branch),
`lym fabric checkout <pr-branch>` (which creates a `<pr-branch>-weft` records branch), and `lym shuttle open`.
It left an empty branch on origin, a records branch named after the author's branch, and a dobby orphan notice with a teardown after the grace period.
The operator also had to check by hand that the warp tracked the remote branch rather than a new local fork.

Closes #325

## What changes

`lym pr review <number>` reads the pull request from the GitHub repository behind origin and makes the pair `pr-<number>`.
The pair's code branch is the pull request's head branch, a local branch tracking origin's at its tip.
Nothing is forked and the add pushes nothing; the author's branch moves only when the operator pushes to it.
The pair's records branch is named after the head branch and is adopted when origin already holds one of that name.
The verb then opens a review agent in the pair, as `lym shuttle open` does, with the role `pr-<number>-review`,
the skills `agents.skills` gives `pr-reviewer`, and the model `--model` names.
An agent that does not open leaves the pair standing, and `agent_error` names the open to run by hand.

The verb refuses, each time naming the way forward:

- an origin that is not on GitHub, or no GitHub token;
- a pull request that is closed or merged;
- a pull request from a fork, whose branch origin does not hold;
- a pair `pr-<number>` that already stands;
- a local branch of the head branch's name;
- uncommitted tracked changes in the prime.

`lym pr remove <number> [--force]` ends the agent and removes the pair with no origin step.
Its records are kept under a local set-aside tag, and a forced removal first keeps the uncommitted paths under a local snapshot tag.
`lym fabric remove` would push the records branch to origin under the author's name, so the review pair never goes through it.

## Design decisions

- **Review-pair record.**
  `internal/prreview` keeps a machine-local JSON record under a new `review-pair` directory of the hub's never-tracked `.lym` (`lymdirs.ReviewPairDirName`), one entry per pair by slug.
  The record is written before the pair is made, so a dobby probe never sees the new pair as an orphan, and a failed add drops the entry.
  A write also drops entries whose pair no longer stands.
- **Dobby.**
  `DobbyOrphans` treats a recorded pair whose pull request is open as named, like a board entry.
  Once the pull request closes or merges the pair is an orphan, and its notice names `lym pr remove <number>`.
  The teardown of a recorded orphan goes through the local removal with `force`, never the archive push an ordinary orphan gets.
  A failed GitHub read, or a pull request left unread when the shared timeout ends, counts as open, so no pair is torn down on a guess.
- **Add over a named origin branch.**
  `fabricengine.AddOptions.OriginBranch` makes the pair's code branch a named origin branch, tracked at its tip, whatever that tip's relation to the acting worktree's HEAD.
  `fabriccore.AddFacts.FromOrigin` and `JudgeWarpLeftover` adopt such a branch as a live pair's is adopted.
  An origin that lacks the branch is refused with `ErrOriginBranchMissing` and a new `origin_branch_missing` refusal, and a local branch of that name with the existing `ErrBranchExists`.
- **Pull requests the package reads only.**
  `internal/prreview` reads one pull request through `githubclient` and opens, edits, merges and closes none.
- **Sandbox coverage.**
  `pr` is an excluded module in `cmd/lym/sandbox_coverage_test.go`: it reads the live GitHub API and opens an interactive agent, which no sandbox scenario may reach.
  `internal/prreview` and `internal/pairteardown` cover it with their own tests.

`docs/overview.md`, `pattern/PATTERN-cli-cobra.md` and `pattern/PATTERN-pair-remote.md` list the new packages and verbs.

## To check by hand

- Run `lym pr review <number>` against a real open pull request of the hub's repository.
  Check that the pair's warp is the head branch tracking origin at its head, that nothing new appears on origin, and that a review agent opens.
  Then run `lym pr remove <number>` and check that origin gains no branch.
- The tests of `internal/prreview` write GitHub's responses by hand instead of taking them from a recorded or shared fixture.
  Check whether that duplicates a fixture other packages already use.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
