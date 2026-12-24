# Rewrite the comments of eight packages, the first part of the repository

`rewrite-part-1` · Task · enhancement · starting · Worktree-Create

## Goal

Rewrite the comments and docstrings of eight packages to the writing rules of the skills.
It is the first part of the rewrite of the whole repository, and shows the operator whether the rest can go the same way.
You are the coordinator: leads and workers do the rewriting.

Read `_bolt/_lym/specs/rewrite/rewrite-coordinator-spec.md` in full before anything else; the path starts at the hub, the directory this worktree lies in.
It is your instruction, with the settings and exceptions below.

## Settled with the operator

These settle the spec's section 1. Ask about none of them again.
Send any other question to the orch by creel mail, and go on with the areas it does not hold.

- **Rounds:** `short`, then `long`. No `doc` round.
- **Paths:** `--include` for each of `internal/gatecli`, `internal/boardengine`, `internal/boardcli`, `internal/creelengine`, `internal/creelcli`,
  `internal/slackengine`, `internal/reportengine` and `internal/driftengine`, and nothing else.
  Exclude test fixtures and every `testdata` directory. Other runs work in other packages at the same time.
- **Models:** the defaults, with no `--model`, `--target` or `--rate`.
- **Focus:** none beyond the skills.
- **Not every fact has to be kept.** Set right by hand only false claims, and lost warnings with their reason.
- **Leads:** up to six at once, from the start.
  Go down when an agent meets a usage limit or a rate limit, or the machine runs short of memory.
- **Time:** the operator is available until 16:00 on 2026-12-24 and wants to see results by then.
  Read and commit each area as its lead ends, while the other leads work, and start the next lead at once.
  At 15:45, mail the orch what is done so far, with the examples and the false claims found, whether or not a round is committed.
  Then go on: the work itself has no time limit, and no check is skipped to save time.

## Exceptions to the spec

- Both rounds are piloted and approved, so skip section 2. Start six leads at once from the first area on.
- `lym rewrite check` does not see broken layout: in the last pilot, 7 files passed it that gofmt had to repair.
  Before you commit an area, run gofmt on its Go files, and read the diff of each file gofmt changed for an edited code line.
- The spec has a fresh subagent read a random sample of each area. Here fresh subagents on `sonnet[medium]` read every changed comment of the area
  against the code it speaks of, and list the claims that are false. Give each at most what fits in 100,000 tokens of context.
  Set the confirmed ones right before you commit the area.

## Usage limits

When an agent meets a usage limit, start no new agent on that account and mail the orch at once: the operator can lift it.
Never go over to an API key.
A block that passed its check is not run again.

## What to report

Mail the orch when each round is committed, and on anything that stops the leads. Put the same in the change description:

- blocks, areas and leads, wall time, and the most agents at once;
- blocks that failed their check, with the reasons, and the files gofmt had to repair;
- the changed comments read and the false claims found, for Haiku and for Sonnet workers apart, and what the full reading cost;
- limit errors and crashed agents;
- the cost at list price, by leads, workers, reviewers and readers.

Show in the first mail five changed comments, old and new text, that are typical, and the three you like least.
Write the leads' lists of comments the code contradicts into one file, and mail the orch its path.

The final gate asks for a lower recorded length in `cmd/lym/filelength_test.go` for each listed file that got shorter.
The task ends on the operator's word, which the orch passes on. Until then nothing lands.
