# Rewrite the comments of four packages as a second rewrite pilot

This rewrites the comments of `internal/weaverengine`, `internal/kwinplace`, `internal/yamlengine` and `internal/discussionparser`.
It is a second pilot before the whole repository is rewritten:
several leads at once, each with many workers and reviewers, and large files on Sonnet in the same round.

The comments, short and long, now say what the code gives rather than how it works, and missing docstrings are written.
The code is unchanged apart from the gofmt alignment of struct fields.

The package doc of `weaverengine` loses most of its account of how a run behaves:
batch attempts, verdicts, the plan-level verify, re-entry and reset.
It keeps a short overview of the exported entry points, the settings and the run directory.

## Pilot report

The `short` round took the comments of at most five lines, and every comment of the large files.
It ran Haiku workers with Haiku reviewers, and one Sonnet worker without a reviewer for each large file.
The `long` round took the longer comments and the missing docstrings, with Haiku workers and reviewers only.

| | `short` | `long` |
|---|---|---|
| Blocks | 63 (54 Haiku, 9 Sonnet) | 35 (Haiku) |
| Areas and leads | 4 and 4 (one area held only 3 blocks) | 2 and 2 |
| Most subagents at once, besides the leads | 56 | 34 |
| Passed first try / second try / failed | 63 / 0 / 0 | 35 / 0 / 0 |
| Haiku workers' peak context, highest / median | 88,616 / 49,807 | 135,834 / 49,228 |
| Sonnet workers' peak context, highest / median | 65,192 / 44,479 | none |
| Haiku workers past 100,000 tokens | none | 2 |
| Wall time | 7 min 17 s | 7 min 0 s |
| Load at busiest (12 threads) | 3.5 | 3.3 |
| Memory still available at busiest (of 30 GB) | 21.2 GB | 21.7 GB |
| Cost at list price | $7.51 | $3.67 |

The two Haiku workers past 100,000 tokens were on `internal/kwinplace/doc.go` (135,834)
and `internal/discussionparser/append.go` (106,261), and cost $0.24 together.
`lym rewrite divide` had estimated 48,777 and 90,701 tokens for them.

Errors found in the random samples:

| Kind | `short` Haiku | `short` Sonnet | `long` Haiku |
|---|---|---|---|
| Sample (blocks, changed comments) | 13, 110 | 4, 77 | 10, 47 |
| False claims | 2 | 2 | 2 |
| Lost warnings | 0 | 0 | 0 |
| Broken rules in new text | 6 | 3 | 5 |
| Rule breaks left standing | 9 | 4 | 2 |
| Comments cut until they said nothing | 1 | 0 | 0 |

The false claims and the emptied comment in the samples were set right by hand.

- **Whitespace gets through:** `lym rewrite check` accepts whitespace changes to code.
  After passed checks in `short`, gofmt had to repair 7 files (6 from Haiku, 1 from Sonnet):
  two had an edited code line such as `seed :=func(`, one a comment that lost its indentation,
  and four misaligned struct fields.
  In `long` gofmt found nothing.
- **Parallel leads:** no usage-limit or rate-limit error, no crashed agent, and nothing got in their way.
  One reviewer got an empty diff because its worker had changed nothing.
  The leads of the two rounds ran on different Claude accounts, so no single account carried both.
- **Cost:** $11.18 for both rounds, of which the leads are $6.93 (62 %).
  The coordinating session and the samplers are not counted.
- **Size:** 306 fewer lines, and 3,184 comment lines in the four packages against 3,492 before.

### Whole repository

Scaled by bytes for each class of file (5,485 ordinary Go files and 384 large ones, 1.1 MB measured to 53 MB),
and counting packages that are already rewritten:

- About $520 at list price: leads $318, Sonnet on large files $93, Haiku `short` $64, Haiku `long` $48.
  A `doc` round is not included.
- About 4,500 blocks in about 225 areas.
  At 4 leads at once and about 7 minutes per area, that is some 6 to 7 hours of lead time, plus sampling and commits.

### Recommendation

Run the whole rewrite with these models and settings, 4 leads at once.

- Three full leads and a small one are what was tested.
  The machine has room for more, but usage limits over hours are untested.
  Go to 6 if the first hour at 4 shows no limit error.
- Before starting, run gofmt on each area before its commit,
  or make `lym rewrite check` refuse a changed code line that differs only in whitespace.
- To cut the largest cost, give leads a shorter block prompt that points at the plan:
  they write every prompt out in full and re-read a growing context at each step.
- Keep the random sample per area.
  No check catches false claims, which ran at about 2 per 100 changed comments in `short` and 4 in `long`.

## To check by hand

- Beyond the Haiku reviewers, only the sampled blocks were checked for errors, and the large files had no reviewer.
  Expect false claims among the other rewritten comments at about the rates above.
- Whether the detail dropped from `internal/weaverengine/doc.go` is wanted anywhere else.

## Merge danger

**Door:** two-way
**Blast radius:** documentation
