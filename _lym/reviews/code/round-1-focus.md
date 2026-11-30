---
round: 1
focus:
  - "internal/testkit/tmuxkit start-time classification (Main, afterRun, leftovers, procStartTicks): does `started < runStart` separate this run's processes from an earlier run's in every case, including equal ticks, an unreadable start time on either side, and a process an earlier run's surviving server, shell or watchdog spawns after this binary started?"
  - "afterRun's kill loop and grace wait: with earlier-run, current-run and watchdog processes mixed, do the wait, the kill, the report and the exit code behave as the doc comments and the board entry say, and do the socket check and sweep that run before the scan treat an earlier run's leftovers consistently with the new rule?"
  - "Visibility of the new machine finding: does a line written for a package that passes reach whoever reads the test or gate output, and does it match how the existing machine findings in gitentry.go are reported and documented?"
  - "Board entry's first step (find which run left reedcli servers and panes alive past its own end-of-package scan): does the diff and the change description answer it with evidence from the code, and are the cause claims in the description and the Root-Cause trailer borne out (end-of-package sweep skipped on a killed binary, lymtemp sweep removing the directory, run directory name reuse)?"
  - "TestAfterRun_ProcessOfAnEarlierRun and the existing afterRun callers passing runStart 0: do they exercise the behaviour their names and doc comments state, and is any added behaviour left uncovered (Main reading the run start, the unreadable-start-time case, the grace wait ignoring earlier processes)?"
  - "Documentation of the rule (tmuxkit package doc, afterRun and leftovers comments, pattern/PATTERN-test-isolation.md): does each statement agree with the code, including the stated reason why an earlier process exists?"
  - "_lym/landing/summary.md: is each claim borne out by the diff, does it respect the rubric's rule on names of the tooling, and do its Merge danger door and blast radius match what the diff can break?"
---

Seed focus for round 1, drawn from the board entry and the review range's diff.
The entries name questions to settle and imply no verdict.
