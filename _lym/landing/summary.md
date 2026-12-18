# Measure typing lag against reed's job-free status bar

`TestTypingLag` (`docs/research/reed/typing-lag`) failed every time it ran.
It required reed's status-format lines to hold `#()` jobs, but `59ce71b62` removed those jobs on purpose.
Since then the bar draws only options that the hub's watchdog pushes, and `TestStatusFormats_RunNoJob` checks that no line holds a job.
Because the test ran only on demand, nothing noticed the failure.

## What changes

- The test measures typing lag against the status bar reed pins now.
  The job assertion and the `reed_no_jobs` case, which measured the bar with its jobs removed, are gone.
  The helpers only that case used are gone too: `statusFormats`, `setStatusFormats`, `statusLines` and `statusJobPattern`.
  The other cases are unchanged: plain tmux, reed as it boots, the mouse off, extra sessions, busy windows and mouse motion.
- The test's `//lym:only` marker now names `finalize` as well as `darn-write`, so the test runs again before a change lands.
  A break in its setup now fails a landing instead of going unseen.

## Design decisions

- The test is rewritten rather than the jobs restored, because the bar runs no jobs by design.
  `59ce71b62` made a redraw start no process.
- No production code changes, so the rewritten test passes on the parent's code as well.
  No test can fail before this fix and pass after it.
- The study's report (`report.md`) is left as it was.
  It records the measurements of its own run, when the bar still had the jobs, and this change does not act on its findings.

## To check by hand

The rewritten test has not been run.
It is a tier 2 tmux test that types into a pty for a few minutes:
`lym gate test --tier 2 --host local ./docs/research/reed/typing-lag -- -run '^TestTypingLag$' -v`.

## Merge danger

**Door:** two-way
**Blast radius:** tests
