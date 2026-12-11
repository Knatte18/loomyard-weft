# Measure Code-Review cost per run over 35 runs after the review cuts

Adds the study `docs/research/review-spend-after-cuts.md` and lists it in `docs/research/README.md`.
It re-runs `docs/research/tokens/review-spend-2026-12-10/reviewspend.py` over the 35 runs with a Code-Review that started from 2026-12-10 15:51:09 to 2026-12-11 10:30.
That window comes after the fork cache fix, the setup-context cut and the drop of the `code-tests` lens with one Code-Review round.
The study sets them against section 2 of the 2026-12-10 report, the 332 runs of 2026-12-03 to 2026-12-08.
It read transcripts only; no model ran.

Findings:

- On the loomyard hub, Code-Review costs $6.38 a run against $6.35 before the cuts.
  The all-hub figure fell from $6.09 to $5.63, but only because tenter runs, at about half the cost, make up more of the window: 7 of 35 against 18 of 332.
- The cost moved from forks to main sessions.
  On loomyard, lens forks fell from $1.54 to $0.91 a run and check forks from $0.79 to $0.45.
  Reviewer main sessions rose from $2.21 to $2.62, and fixer main sessions from $1.33 to $1.81.
- Reviewer sessions per run rose from 1.33 to 1.44 on loomyard.
  10 of 27 runs started a second reviewer session and two a third, $0.59 a run in reviewer main sessions.
- No fork start missed the cache: 0 of 234, against 618 of 2,724 before.
- The bouncer's setup share fell: seed 60.4% to 29.3%, judge 72.9% to 46.7%, verify 48.8% to 30.0%.
  One bouncer session a run would still cost $4.70 more over the window.

## Design decisions

- The script gains one table, the Code-Review cost per run by role and thread kind over every hub and per hub.
  The task asked for loomyard runs, but the earlier baseline is all hubs.
  Without the per-hub split, the all-hub fall would read as a saving.
  The earlier report's own figures still come out unchanged: the before window reproduces 332 runs, $2,022.59 and 1.30 reviewer sessions a run.
- The window ends at 10:30 on 2026-12-11.
  The last Code-Review message among those runs came at 10:54.
  Runs that started later had not reached Code-Review when the script ran.
- The script counts an `arbiter` session as Code-Review whichever segment it arbitrates, as the baseline did.
  The report names the one run this adds, a tenter run with only a Discussion arbiter.
- Only one run's later reviewer sessions were read to see what started them, and the report says so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
