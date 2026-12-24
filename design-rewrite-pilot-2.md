# Second rewrite pilot: four packages, parallel leads, and large files on Sonnet

`rewrite-pilot-2` · Task · enhancement · starting · Worktree-Create

## Goal

Run a second pilot of the rewrite of this repository's comments, over four packages, before the operator releases the whole rewrite.
It tests what the first pilot did not: several leads at once, each with many workers and reviewers at once, and large files on Sonnet in the same round.
You are the coordinator: leads and workers do the rewriting.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else; the path starts at the hub, the directory this worktree lies in.
It is your instruction, with the settings and exceptions below.

## Before it starts

The production build of `lym` must hold commit `37802ef94`, which added the reviewers and the large-file worker.
`lym version` prints the build's revision. If that build lacks the commit, stop and tell the orch.

## Settled with the operator

These settle the spec's section 1; ask about none of them again.

- **Rounds:** `short`, then `long`. No `doc` round.
- **Paths:** `--include` for each of `internal/weaverengine`, `internal/kwinplace`, `internal/yamlengine` and `internal/discussionparser`,
  and nothing else. Exclude test fixtures.
- **Models:** the defaults, with no `--model`, `--target` or `--rate`:
  `haiku[medium]` workers and fresh `haiku[medium]` reviewers,
  and one `sonnet[medium]` worker without a reviewer for each large file.
- **Focus:** none beyond the skills.
- **Not every fact has to be kept.** Set right by hand only false claims, and lost warnings with their reason.

## Exceptions to the spec

- This whole task is the pilot, so skip section 2: divide each round over all four packages at once.
- Start every lead of a round at the same time, not one first. By the packages' sizes, expect about three leads in `short`,
  which also takes the large files, and about three in `long`.

## Caps

- One pass over each round, and at most four leads at once, each with at most 20 subagents at once.
- Run a failed block again at most once. A block that fails twice is a result: write it down and leave its files unchanged.
- Stop and ask the orch if a round divides into more than four areas.

## What to report

Give the orch these for each round by creel mail, and put them in the change description:

- blocks, areas and leads, and the most agents that ran at once;
- blocks that passed at the first try, passed at the second, and failed, with the reasons;
- the peak context of the workers, the highest and the median, for Haiku and for Sonnet apart, and any Haiku worker past 100,000 tokens;
- the errors found in the random samples, by kind, for Haiku and for Sonnet apart;
- wall time for the round, and the machine's memory use and load at its busiest;
- usage-limit or rate-limit errors, crashed agents, and anything that got in the way of running leads in parallel;
- the cost at list price, and what it suggests for the whole repository.

End with a recommendation: whether the whole rewrite can go with these settings, and how many leads at once.
