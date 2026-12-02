# Research: why the darn writer hands a red gate to the gate fixer

Adds `docs/research/loom/darn-red-gate-rate-2026-12-02/report.md`, a measured report on why most darn runs now reach the cold gate fixer.
It changes no code.

## What the report finds

- It samples 20 darn runs whose fixer started from 2026-11-26 on and 10 whose fixer started before 2026-11-10, read from transcripts and gate run records.
- The verify gate's comment-line lint, which runs before any test, caused 18 of the 20 recent hand-overs and 8 of the 10 baseline ones.
  The other recent reds were one stale help-text length cap and one memory-guard kill of a test binary.
- No sampled writer ran `lym loom lint-comments` (0 of 30), the darn stencils never mention it, and the live `darn-write` gate key lists no `comments` lint.
- In the 18 recent lint episodes, the fixer's full gate re-runs took 11,443 s of 15,718 s, 73% of its time.
  A recent lint-red episode has a median of 814 s against 400 s for the baseline's.
- The lint also hides tests: one sampled run's two test failures showed only after the fixer cleared the lint.

## What the report cannot show

The sample holds only runs that had a fixer, so it gives each cause's share of episodes, not a rate per run.
The report says so and marks its estimate of the rise from 50% to 78% of runs as arithmetic on two small samples.

## What the report recommends

It ranks five fixes by the cause each addresses: a writer-side lint step, a reflow before a fixer is spawned, a lint-only re-run after a comments-only fix,
one verify round that reports lint and tests together, and a retry for a memory-guard kill.
It also lists the fields a durable fixer-episode record should hold.

## Design decisions

- The report stays inside the cap of 20 recent and 10 baseline runs, existing transcripts and gate run records, with no new runs and no model spawned to measure.
- The baseline has no gate run records, which start on 2026-11-18, so its gate-wall column reads `n/a`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
