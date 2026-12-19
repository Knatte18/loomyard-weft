# Cut the git processes of a pair add in the fabric engine and the hub builder

`fixture-pair-add-cheap` · Task · enhancement, git, gate, testkit · draft

Depends on: [`git-reads-in-process`](design-git-reads-in-process.md), [`finalize-read-sharing`](design-finalize-read-sharing.md)

## Why

The run loomcli-pair-beam-git-cut measured on 2026-12-19 that each `hubforge.AddPair` costs about 46 git processes in `fabricengine.Add`:
two pushes with their transport children, worktree add and repair, ls-remote, and the origin.json commit.
Hub templates hold 1,435 of loomcli's git processes, and every package that builds pairs pays the same.
Separately, `fabricengine`'s `UnsettledLandings` runs `log --first-parent` about 80 times in pairteardown's tests, and the push path fetches again.

## Change

- Fold the pair add's two pushes into one, and drop the ls-remote and worktree repair where the add just made the branch.
- Read `UnsettledLandings`' first-parent history once per call through the in-process reader, not one log per landing.
- Production behavior stays the same; the hub builder's fixtures follow.

## Done when

A pair add costs at most half its git processes today, measured with the git census as `docs/research/git-call-census.md` describes.

## How to run it

Split the work by area and hand each to its own subagent.
