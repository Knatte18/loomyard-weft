# Measure typing lag against reed's job-free status bar

`TestTypingLag` (`docs/research/reed/typing-lag`) failed because it required reed's status-format lines to hold `#()` jobs.
`59ce71b62` removed those jobs on purpose, so that a redraw starts no process.
The bar now draws options that the hub's watchdog pushes, and `TestStatusFormats_RunNoJob` checks that no line holds a job.
The failure went unnoticed because no landing ran the test.

## What changes

- The test measures typing lag against the status bar reed pins now.
  The job assertion and the `reed_no_jobs` case, which measured the bar with its jobs cut out, are gone,
  along with the code only they used.
- Each case types 60 keys instead of 200, which keeps the package within the 60 s budget.
  New runs are not comparable with the 200-key figures in `report.md`,
  and with 60 samples the logged p99 equals the max.
- The test's `//lym:only` marker adds `finalize`, so it runs before a change lands and a break in its setup shows.

## Design decisions

- The test is rewritten rather than the jobs restored, because the bar runs no jobs by design.
- No production code changes.
  The rewritten test would pass on the code before this change too, so no test fails before the fix and passes after it.
- `report.md` is unchanged: it records its own runs, made while the bar still had the jobs.

## To check by hand

- `typinglag_linux_test.go:35`, package time at `finalize`: with 200 keys per case the package took about 100 s,
  over the 60 s budget.
  With 60 keys, one run of `TestTypingLag` passed with the package at 38.7 s.
  Check that the time stays within budget on a loaded machine.
- `typinglag_linux_test.go:479`, real-time bound at `finalize`: the test fails when more than a tenth of a case's keys
  are not echoed within 2 s, and a loaded enough machine could reach that.
  The bound is kept as it was: the largest single-key echo time in `report.md`'s results is 1299.26 ms, in `plain_busy`.

## Merge danger

**Door:** two-way
**Blast radius:** landing
