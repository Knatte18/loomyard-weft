## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-24): Changes to the brief during the rewrite, and the results the change description states

Decision:

The operator changed the brief during the rewrite, through the parent: a fresh checker per area started the readers, verified their findings and corrected the comments, from short area 14 on; long areas 07 to 09 carried a focus of two lines (leave a sentence about failure out and never turn it into a rule for the caller; keep each qualifier that limits a claim to one case); and the change lands once the gate is green and every false claim and lost warning the readers confirmed is corrected. Both hold.

The brief asks that the change description state the results. The coordinator measured them:

- 28 areas and 536 blocks over 551 files. Round short: 365 blocks, 19 leads, 26 minutes, at most 111 agents at once. Round long: 171 blocks, 10 leads, 26 minutes, at most 117 agents at once.
- With comments and spacing stripped, all 551 files equal their state before the rewrite.
- New false claims per 100 changed comments read, all corrected: short, Sonnet workers 1.6 (20 in 1225) and Haiku workers 3.2 (89 in 2753); long, Haiku workers 16.3 without the focus (50 in 306) and 14.4 with it (19 in 132). A long comment makes many claims, and each false one counts.
- Also corrected: 110 false claims older than the rewrite, and 9 lost warnings.
- Five long files had grown past the file length guard; their comments were shortened and read again, which found 1 new and 3 older false claims, corrected. The recorded lengths of cli.go and verify.go are lowered.
- Three blocks failed their first check: one for a changed code line, put back, and two whose agent a usage limit cut off, finished afterwards. gofmt repaired 18 files, alignment and comment indentation only.
- Cost at list price: 125.25 dollars, of which leads 33.37, workers 28.04, reviewers 3.15, readers and checkers 46.72, and the coordinator 13.97.
- Left as they were: 323 comments that leads and workers say the code contradicts, which no reader confirmed.

Rationale: The brief has the change description carry the report, and the description is written from this record and the diff alone.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
