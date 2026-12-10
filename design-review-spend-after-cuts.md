# Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed

`review-spend-after-cuts` · Note · research

Depends on: [`review-spend-remeasure`](design-review-spend-remeasure.md)

The study docs/research/tokens/review-spend-2026-12-10/report.md found only two Code-Review runs, both on the tenter hub, after 9f3c9b021 landed, too few to compare with the per-run figures of the runs of 2026-12-03 to 2026-12-08 ($6.09 a run).

Once some tens of loomyard runs that started after 2026-12-10 15:59:40 have finished Code-Review, run `python3 -I docs/research/tokens/review-spend-2026-12-10/reviewspend.py --after 2026-12-10T15:51:09+01:00 --before <a time past those runs>` and report the per-run and per-role cost, the reviewer sessions per run, the fork starts that miss and the bouncer setup share, against section 2 of that report. Transcripts only: no model runs and no replays.