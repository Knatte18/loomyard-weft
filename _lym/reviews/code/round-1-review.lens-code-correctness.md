```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff (`e779db993..HEAD`).

**List: functions and branches changed**

The diff changes no function, branch or error path. It touches three markdown files, so there was no code to step through. The only machine-read content is the two yaml preambles and the two index entries, which I read against the rules in `pattern/PATTERN-research-preamble.md`. I did not run the test.

| Item | Case | Result |
|---|---|---|
| `fixers-on-sonnet-2026-11-03/report.md` preamble | Folded `outcome: >-` scalar holding backticks, brackets and semicolons. Status is `acted-on`. | Correct: it is valid as a block scalar, the status is allowed and the five fields are unchanged. |
| `test-targets-bench-2026-11-07.md` preamble | Folded scalar with a colon at a line end ("lost its subject:"). Status is `declined`. | Correct: a colon inside a block scalar is literal text. The outcome is not empty and says why. |
| README entry for `fixers-on-sonnet` | An `acted-on` outcome must open with none of the status words. | Correct: it opens with "the hub's". |
| README entry for `test-targets-bench` | A `declined` outcome must open with the status. | Correct: it opens with "declined;". |
| 19 s against 43.9 s | Are both the same kind of figure? | Correct: both are `internal/fabricengine` package time at tier 1. The 19 s is at `test-time-remeasure-2026-12-06/report.md:51` and `:277` (18.96), and the 43.9 s is in the report's own results table. |

**Findings**

None.

**Tool calls**

None. The inherited context held everything this lens needed.
