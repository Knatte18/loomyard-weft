# Cold gate fixer passes lym gate test while loom's comment lint then rejects its work and spends gate attempts

`cold-fixer-comment-lint-blind` · Note · bug, loom, lint, gate

Imported from [issue #384](https://github.com/Knatte18/loomyard/issues/384).

## What happened

In a Darn-Write run, the gate's comment lint rejected rounds that no test had judged, and each rejection counted toward the gate's attempts.

- The first arrival found 53 comment line findings.
- The cold fixer fixed them and replied that `lym gate test --gate darn-write` passed with exit 0.
- The next arrival, right after that reply, still failed with one comment finding:

```
loomshed: verify gate found comment line findings gate="Darn-Write gate" attempt=2 count=1
internal/farmlisten/dependencies.go:2: line length
```

- Later in the same spawn, a newly committed comment drew another single finding (`attempt=7 count=1`). It fell in the last of the three chair attempts, and the run halted `blocked` when the next arrival reported it again.

## Why it is abnormal

`lym loom lint-comments --base <commit>` checks exactly this, uncommitted edits included. Neither of the two cold fixer transcripts checked mentions the verb, in the prompt or in a command. A fixer's passing `lym gate test --gate darn-write` did not show that loom's gate would accept the comments, so a mechanical line break cost whole attempts and a further fixer spawn.

## What to do

- Name `lym loom lint-comments`, with the base the gate lints from, in the cold fixer prompt and in the writer prompts of gated rows.
- Make `lym gate test --gate <key>` lint comments from the same base as loom's verify gate, or print that it did not lint them.
- Consider not charging a comment-lint-only rejection against the attempt budget.

Provenance: task slug `farm-language-seam`, note `loom-halt.md`.
