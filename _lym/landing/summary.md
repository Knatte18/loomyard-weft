# Rewrite the comments of eight packages to the writing rules

This rewrites the comments and docstrings of `internal/gatecli`, `internal/boardengine`, `internal/boardcli`,
`internal/creelengine`, `internal/creelcli`, `internal/slackengine`, `internal/reportengine` and `internal/driftengine`,
test files included, to the repository's writing rules.
It is the first part of a rewrite of the whole repository, and the results below show whether the rest can go the same way.

The change is meant to alter no behaviour.
Apart from comments and Go layout, it lowers the recorded lengths of `internal/boardcli/cli.go` and `internal/driftengine/verify.go`
in `cmd/lym/filelength_test.go`.
With comments and spacing stripped, all 551 rewritten files equal their state before the rewrite.

## How the comments were checked

Agents rewrote the comments in two passes, short comments first and then long ones,
and other agents read the changed comments against the code.
The false claims and lost warnings those readers confirmed are corrected.
In the last three areas of the long pass, the rewriting agents had two extra instructions:
leave a sentence about failure out rather than turn it into a rule for the caller,
and keep each qualifier that limits a claim to one case.

## Results of the rewrite

- 28 areas and 536 blocks over 551 files.
- Short comments: 365 blocks, 19 coordinating agents, 26 minutes, at most 111 agents at once.
- Long comments: 171 blocks, 10 coordinating agents, 26 minutes, at most 117 agents at once.
- Three blocks failed their first check: one for a changed code line, which was put back,
  and two whose agent a usage limit cut off, which were finished afterwards.
- `gofmt` repaired 18 files, in alignment and comment indentation only.
- A usage limit on one account cut off agents in three areas of the long comments.
  The coordinating agents of two of those areas were moved to another account, stalled at a dialog there and were stopped.
  A new agent finished the five open blocks of one of them, and the blocks of the other had all passed.
  No finished work was lost.

New false claims per 100 changed comments read, all corrected.
A long comment makes many claims, and each false one counts.

| Comments | Rewriting model | Rate per 100 | False claims / comments read |
| --- | --- | --- | --- |
| Short | Sonnet | 1.6 | 20 / 1225 |
| Short | Haiku | 3.2 | 89 / 2753 |
| Long, without the two extra instructions | Haiku | 16.3 | 50 / 306 |
| Long, with them | Haiku | 14.4 | 19 / 132 |

Also corrected: 110 false claims older than the rewrite, and 9 lost warnings.
The comments of five long files were then shortened and read again,
which found 1 new and 3 older false claims, also corrected.

Cost at list price was 125.25 dollars:

| Role | Dollars |
| --- | --- |
| Coordinating agents of the areas | 33.37 |
| Rewriting agents | 28.04 |
| Reviewers | 3.15 |
| Readers and checkers | 46.72 |
| Overall coordinator | 13.97 |

## To check by hand

323 comments that the rewriting and coordinating agents say the code contradicts, and that no reader confirmed,
are left as they were.

## Merge danger

**Door:** two-way
**Blast radius:** documentation
