# Card 11 — remeasure-doc

**Create:**
- `docs/research/speed/fabric-core-remeasure-2026-12-01.md`

**Extends:**
- `docs/research/README.md`

**Intent:**
The close-out measures the restructure (D10) and writes the result as a research doc under `docs/research/speed/`, with one index line in `docs/research/README.md`'s "speed — test and start time" section in that file's line format.

The implementer creates no worktree of its own, so it asks its parent with `lym creel post --parent --expect-reply` for a checkout of `d87a9ce24`, the commit before the foundation part `3fbf277ca`, and measures in one session on one machine:
that checkout and this branch's final tree, each with at least two tier1 runs through `lym gate test --wait --tier 1`, taking the median,
and recording at each run's start the one-minute load from `/proc/loadavg` and the gate slots held, as `docs/research/speed/fabric-test-speed-survey-2026-11-03.md` does.

The doc records, before and after:
the tier1 wall time of `internal/fabricengine` and of `internal/fabriccore` (absent before);
the count of hub copies, pairs, fresh clones and second clones their tests make, read from git trace2 files with `LYM_FIXTURE_GIT` as the survey reads them;
the whole tier1 run's wall time;
the tier1 time the D12 moves added to the packages that received tests (`internal/ideengine`, `internal/fabriccli`, `cmd/lym` and any other the parts moved tests into);
how many packages left `internal/fabricengine`'s gate scope;
and fabric's test lines before and after, over the test and testkit files of `internal/fabricengine`, `internal/fabriccore`, `internal/fabriclayout`, `internal/fabriccli` and `internal/testkit/fabrickit`.
It states the target, a cut of at least half of both fabric packages' tier1 time together, with the whole tier1 run shorter by at least the time fabric saved less the time the receiving packages gained,
and reports the measured cut whether or not it meets the target, since no measure of the rule tests' share exists.
The doc is a measurement report, so its numbers record that one session.

**ImpactSummary:** documentation only: one new research doc and its index line in `docs/research/README.md`; no code changes.

**Commit:** 11: Research: remeasure fabric's test time after the core restructure
