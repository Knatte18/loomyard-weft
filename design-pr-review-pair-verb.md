# One verb to check out a colleague's pull request in a pair and open a review agent on it

`pr-review-pair-verb` · Task · feature, fabric, shuttle · starting · Worktree-Create

Depends on: [`fabric-git-reads-typed`](design-fabric-git-reads-typed.md)

Imported from [issue #325](https://github.com/Knatte18/loomyard/issues/325).

## What was seen

To review a pull request a colleague opened on the hub's repository, the orch had to put four steps together by hand:

1. `git fetch origin <branch>` in the prime.
2. `lym fabric add <slug>`, which forks a throwaway branch (`<user>/<slug>`) from the prime's HEAD and pushes it and its records branch.
3. `lym fabric checkout <pr-branch>` in the new pair, which switches the warp to the remote branch and creates a `<pr-branch>-weft` records branch.
4. `lym shuttle open --role <name> --model ... --skill ...` in the pair, for an interactive agent to discuss the pull request with the operator.

Its side effects:

- An empty `<user>/<slug>` branch on origin that nothing uses.
- A records branch named after someone else's branch.
- A dobby orphan-pair notice, since no board entry or batten record names the pair, with a teardown 24 hours later.

The orch also has to check by hand that the warp tracks the existing remote branch at its head, and has not forked a new local branch of the same name.

## Wish

One verb, such as `lym fabric review <pr-number>` or `lym pr review <pr-number>`, that:

- Resolves the pull request's head branch through `gh`, fetches it and makes a pair whose warp checks out that branch, tracking origin at its remote head, with no throwaway branch forked or pushed.
- Keeps the pair's records local, or under a name that cannot collide with the author's branches.
- Records the pair as a review pair, so dobby does not report it as an orphan, and removes it when the pull request closes or the operator removes it.
- Opens an interactive review agent in the pair that has the pull request number and loads the hub's review skills, like `lym shuttle open`.
- Refuses a pull request from a fork, or handles it explicitly.
- Never pushes to the author's branch unless the operator asks.