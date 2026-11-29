---
round: 1
focus:
  - "`internal/beamcli/dobbydeps.go`, the `Runs` seam: follow every caller of that seam and of `hubDobbyDeps`/`hubDobbyDepsStarting`, and settle whether each listed run's `beam.autonomy` is checked on the dobby's own ticks as the board entry asks, including ticks or dobby states that list no runs, and whether any caller that should post nothing can now post."
  - "`runAutonomyStamps.level`/`tellRefusal` now run on every listing: settle what a failing post (for example no orch strand recorded) does tick after tick in warnings, retries and tick delay, since the post is synchronous inside the listing."
  - "The once-per-episode promise under tick-driven reads: trace the `told` map across done, kept, cleared and re-created runs, a read that fails without a refusal, concurrent mail stamping and a dobby re-exec, and settle whether a refusal can repeat or be suppressed."
  - "Which runs `battencli.DobbyRuns` leaves out of its listing (unreadable seed, parent, status or records): settle whether a run whose halts reach the orch can still go unchecked, against the board entry's 'each listed run'."
  - "`internal/beamcli/dobbynoticestamp_integration_test.go`: compare the refactored stamp test with its base version for dropped or widened assertions, and settle whether the new listing test would fail without the fix and covers the once-per-episode behaviour across repeated listings."
  - "Doc comments, the `beamcli` package doc, `_lym/landing/summary.md` and its Merge danger lines, and the commit's `Root-Cause:` trailer: check each claim against the diff and the code, and whether any other repository document describes when a refused `beam.autonomy` is told and now disagrees."
---

Seed pass: no round has been judged.
The diff adds an autonomy read, with its possible refusal post, to the run listing, so the entries centre on the listing's callers and on how the episode state behaves at tick frequency.
