# lym pr review: a colleague's pull request in a review pair with an agent

Reviewing a pull request someone else opened took four steps by hand: a fetch in the prime, `lym fabric add`, `lym fabric checkout` onto the pull request's branch, and `lym shuttle open`.
Those steps left a throwaway `<prefix><slug>` branch pushed to origin, a records branch named after the author's branch, and a pair the dobby reported as an orphan and tore down a day later.
`lym pr review <number>` replaces them with one verb.

## What changes

- **Fabric add over a named origin branch.**
  `fabricengine.AddOptions.OriginBranch` makes the pair's code branch a local branch tracking that origin branch at its tip, in place of the slug's own branch.
  Nothing is forked for it, whatever the tip's relation to the acting worktree's HEAD:
  `fabriccore.JudgeWarpLeftover` adopts the tip of a named origin branch as it does a live pair's, instead of refusing it as a removed pair's leftover.
  Origin lacking the branch is the new refusal `AddRefusalOriginBranchMissing`, returned as `*fabricengine.ErrOriginBranchMissing`, with nothing made.
  The records branch forks from the acting worktree's as for any pair, and `Add` still pushes nothing.
- **`internal/prreview`.**
  `Review` reads the pull request from GitHub, refuses one that is closed, merged or from a fork, and refuses a pair `pr-<number>` that already stands.
  It then makes that pair over the head branch, records it in a machine-local review-pair record under the hub's `.lym/review-pair/`, and opens the review agent.
  The agent opens through a `lym shuttle open` child in the pair, with the role `pr-<number>-review` and the skills `agents.skills` gives `pr-reviewer`, followed by the hub's language skills.
  An agent that does not open leaves the pair standing and names the open to run by hand.
- **`internal/prcli`**, mounted in `cmd/lym/main.go`: the `lym pr` group and its `review <number> [--model <spec>]` verb.
- **The dobby's orphan read.**
  `battencli.DobbyOrphans` counts a recorded review pair whose pull request is open as no orphan.
  Once the pull request closes or merges, the pair is an orphan, and the existing orphan teardown archives its tips and removes it after the grace.
  A failed GitHub read keeps the pair and logs once per episode.
  A hub with no review pair makes no GitHub call.

## Design decisions

- The verb lives in a new `lym pr` module, not under `lym fabric`.
  `PATTERN-fabric-boundary` keeps fabric free of shuttle, and opening the agent needs it.
  Fabric gains only the general `OriginBranch` option.
- The GitHub read goes through `githubclient` and go-github's read of one pull request, as `fabriccli/openprheads.go` does.
  It does not go through `internal/pullrequest`, whose import the guard in `cmd/lym/ghguard_test.go` keeps to the code that opens, merges or closes pull requests.
  `prreview` opens, edits, merges and closes no pull request.
- The pair's records stay local: no push is spawned after the add, so origin gains neither a throwaway branch nor a records branch.
  The author's branch moves only when the operator pushes to it.
- A closed pull request's pair goes through the orphan teardown rather than a teardown of its own.
  That teardown already archives tips origin lacks, leaves origin's branches alone and waits out a grace during which the operator can still look.
  `lym fabric remove pr-<number>` removes the pair sooner.
  The next review-pair record write then drops the removed pair's entry.
- `lym shuttle open` takes no prompt, so the agent learns the pull request number from its strand role, `pr-<number>-review`, and from the pair it runs in.
- A local branch already named like the head branch is refused with the existing `ErrBranchExists`, which names how to delete it.
  Adopting it would hand the reviewer a stale branch instead of origin's head.

## Tests

- `fabriccore`: `TestAddFlow` gains the `OriginBranchMissing` stop row, and the leftover judgement gains the named-origin-branch rows.
- `fabricengine`: `TestAdd_WiresAPairAndRollsBackAFailedOne` gains a subtest that makes a pair over a diverged origin branch.
  It checks the pair tracks the branch at origin's tip with nothing pushed, and that an absent origin branch is refused with nothing made.
- `prreview`: tier-0 tables for the pull request mapping (same repository, fork, merged with its repository gone, closed) and for `OpenReviews`.
  A tier-1 test drives `Review` on a hub whose origin holds a colleague's branch, with GitHub and the agent open faked.
  It checks the pair, its upstream, the local-only records, the record and the agent's directory, role and skills, then the three refusals.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
