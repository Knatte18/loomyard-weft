# Bench Opus 5.6 against Opus 5.5 as writer and reviewer

The alias `opus` follows the newest model, so roles on it moved to `claude-opus-5-6` when it came out on 2026-12-21.
`docs/research/model-bench-opus-5-6.md` reports whether that is a gain, from one landed task:
each model wrote the change from the same commit, then each reviewed one and the same change with a three-lens fan, both at medium effort.
Two blind judges on Fable 5.2 compared the results.

| | Opus 5.5 | Opus 5.6 |
| --- | --- | --- |
| Write, prompt to finish | 626 s | 442 s |
| Write, output tokens a second | 105 | 129 |
| Write, cost | $3.62 | $3.78 |
| Write, medium-impact defects | 2 | 0 |
| Review, prompt to finish | 320 s | 308 s |
| Review, output tokens a second | 117 | 130 |
| Review, cost | $2.51 | $3.04 |
| Review, findings that hold, high and medium impact | 3 | 5 |

Both models started every fork, ran them at once, waited for them and used their findings.
The report recommends 5.6 for every role on Opus, which needs no setting changed.
The writer and reviewer recommendations rest on one sample each; those for implementer, fixer and orch are not measured.

## Design decisions

- The report covers Opus alone; Sonnet has a bench of its own, and the two families are not compared.
- Dollars use the five-minute cache-write price, since the sessions wrote that cache; the figures at the one-hour price stand beside them.
- The follow-ups are listed in the report only. Two are faults still in the code:
  the runner behind webster's verbs sets no launch estimate, and a resumed session's span starts at its resume.
- The report was written by a session on Opus 5.6, and says so.

## Not run

- No test of either written change has been run.
  Both are kept as `change.diff` against `0312ee037` under `docs/research/model-bench-opus-5-6/write/`.
- Whole darn runs with their verify gates were not measured; the report says what such a trial should cover.
- No test of this repository was run on this change, which adds documents and data alone.

## Merge danger

**Door:** two-way
**Blast radius:** docs
