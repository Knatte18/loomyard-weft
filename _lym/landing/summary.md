# Study Code-Review cost per run after the cuts, and the fixer's spend

Adds the study `docs/research/tokens/review-spend-2026-12-10/report.md`, the two scripts that produce its tables, the per-session fixer data, and its entry in `docs/research/README.md`.
No code or config changes.

## What the study finds

- **The cost after the three cuts rests on two runs.**
  The cuts are the fork cache fix `ae0bf43bf`, the setup-context cut `7606aaea2` and the one-round cap with the `code-tests` lens dropped, `9f3c9b021`.
  Only two runs with a Code-Review started after the cap landed and before this study, both on the tenter hub.
  Their Code-Review cost $3.44 a run. The runs that started 2026-12-03 to 2026-12-08 cost $6.09 a run.
  The report gives the per-role figures for both and says the sample is too thin to compare.
- **The fork cache fix holds for the fixer.**
  Before it, 322 of 1,503 fixer forks missed the cache. After it, none of 129 missed.
  Before the cuts, fork misses were 19.2% of Code-Review spend.
- **The setup cut shrank every Code-Review setup.**
  The bouncer seed's setup prompt fell from 26,286 tokens to about 15,600 and the judge's from 34,253 to about 18,400.
  Setup is still 36% of a seed session and 51% of a judge session.
- **One bouncer session a run would cost $22.19 more over six days.**
  Two thirds of the passes start more than five minutes after the previous one ended, so a single session would write its context to the cache again.
- **The fixer's context is mostly setup and orientation.**
  Over 416 sessions from 2026-12-03 to 2026-12-10, the median context is 72,942 tokens at the first code edit and 86,136 when the check forks spawn.
  The check forks are 36.2% of fixer spend.
- **Neither split of the fixer saves enough to build.**
  Forking the fixing work would save $6.87 over eight days, 0.9% of fixer spend.
  Cold fixers taking two findings each would cost $861.97 more.
  A cold checker in place of a check fork breaks even at about 16k tokens of start context for the median fork, which is less than a checker would need to read.
- **Ranked next cuts.**
  First, the fixer on Haiku: a ceiling of $669 a week, untested.
  Second, the check forks writing their own lens-report files: about $26 a week.
  Third, split (b): about $6 a week.

## Design decisions

- The study measures the fixer from the transcripts of 2026-12-03 to 2026-12-10.
  It reports the cost after the cuts only as the thin sample it has, marked as such.
  A follow-up note, `review-spend-after-cuts`, re-runs `reviewspend.py` once more loomyard runs have landed.
- The per-run baseline comes from runs that started 2026-12-03 to 2026-12-08, priced by the same script.
  The 2026-12-02 study gives row totals for its week but no per-run figure for the Code-Review rows.
  Reading those transcripts runs no model.
- Both scripts import `spend.py` from the 2026-12-02 study's folder rather than copy its price table and rules, so the figures compare with that study.
  They set `sys.dont_write_bytecode` so the import leaves no cache in that folder.
- The split estimates keep each turn's own work and change only what the turns read and write.
  The report states each split's model.

## To check by hand

- From the repository root, run `python3 -I docs/research/tokens/review-spend-2026-12-10/reviewspend.py` and `python3 -I docs/research/tokens/review-spend-2026-12-10/fixer.py`.
  The tables should match the report's.
  Runs still in progress add messages, so the thin sample's figures can grow.

## Merge danger

**Door:** two-way
**Blast radius:** docs
