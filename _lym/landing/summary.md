# Audit 17 landed runs and propose six agent environment changes

This adds a study of the 17 runs landed from 2026-12-22 to 2026-12-23T15:31:09Z,
`docs/research/retro/retro-20261223-153109/report.md`, with the figures behind it and a line in the research index.
It changes no code, test or prompt.

The report proposes, most severe first:

1. Have the retro scripts read the transcripts of every Claude account.
   They read `~/.claude/projects` alone, found none of the 17 runs there, and still exited 0 with empty tables.
2. Stop reviewing a change description that the Describe row then writes anew.
   22 of 110 code review findings were about that text, and what the review added was mostly lost.
3. Lint the help text cap and the test count before a commit.
   The cap took a fixer in five runs.
4. Merge the parent again before a landing fixer starts on a failure its task did not cause.
   One fixer repeated a fix that had landed three minutes earlier.
5. Give the Describe session its diff in pieces, as the code reviewer gets it.
6. Drop the `cd` rule from the subagent brief, or guard it.

## Design decisions

- `retro.sh` and `forkaudit.sh` ran twice.
  The first run found no transcript, so the second read a temporary directory that joined the two accounts' transcripts.
  The committed figures are from the second run, and the report says so.
- The costs in `figures.md` are incomplete, since the usage records of many sessions hold no price.
  The report takes its costs from `tokencount.md`.
- The proposals are filed nowhere else: the operator picks which of them to act on.

## To check by hand

- No test was run on this change.
  `cmd/lym/researchpreamble_test.go` checks the report's preamble and its index entry.
- Proposal 2 rests on the Describe reviewer covering the merge danger section, which the study did not check.

## Merge danger

**Door:** two-way
**Blast radius:** docs
