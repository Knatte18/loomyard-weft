# Retro script: read the transcripts of every account, and fail when it finds none

`retro-reads-every-account` · Task · enhancement, tools · starting · Worktree-Create

Depends on: [`remove-webster`](design-remove-webster.md)

The retro script misses the transcripts of every session that ran under a numbered account, and still exits 0.

## What was seen

`tools/retro/retro.sh` reads one transcript root, `~/.claude/projects` by default.
Sessions run under numbered accounts, such as `~/.claude-account1/projects`, and one run's sessions can be split over two of them.
For the 17 runs of the last retro it found no transcript, wrote empty tables and exited 0,
so a retro that trusts it reports no refusal and no outlier.
Runs whose usage records hold no price were counted as $0 in the cost medians.

## The change

- Read the transcript root of every account the hub lists, and merge the sessions of one run.
  `tools/tokencount` already finds sessions under every account.
- Exit nonzero when no named run has a transcript.
- Leave an unpriced session out of the cost medians and outliers, or take its cost from the token counts.
- Print enough of a fork's id to tell the forks of one run apart: the first eight characters are `agent-` and two more.
- Correct the transcript path in `contracts/stencils/retro/retro-template-task.md`.

`tools/forkaudit` is not part of this: it is removed with Webster.

Operator decision (2026-12-23): do proposal 1 of the retro.
Source: `docs/research/retro/retro-20261223-153109/report.md`, proposal 1.
