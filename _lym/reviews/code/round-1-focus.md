---
round: 1
focus:
  - "Tool-skip detection in internal/gatecli/counters.go: does the go-json counter see the skip reason in every shape a test can print it (output past whatever bound testLines keeps, subtests and their parents, package-level skips), and which lines that are not a skip reason can match missingToolSkip on a skipped test?"
  - "Tool-skip coverage against the repository's real skip messages and tiers: which skips for a missing host tool do not match the pattern, and what happens on the vstest path, measured against the board entry's demand that no pass is carried green when its tests skipped for a tool the chosen host lacks?"
  - "Green record: trace every path that writes a pass or a carryable entry (runGreenAware, carried-part and whole-entry writes, copies runs, the budget re-run and follow-up runs, the farm fallback and local rerun, guard runs) and settle whether toolSkipped reaches each of them."
  - "farmRerunCause with tool skips in internal/gatecli/farmroute.go: what becomes of a farm attempt that also has real failures, timed out or hit another rerun cause, what does an explicitly requested farm host do, and what happens when the tier's one rerun is already spent?"
  - "Output wording across exit codes and hosts: is toolSkipLine's claim and way forward correct when the run failed, when it ran as the farm attempt that is about to be rerun, and when the local rerun still skips; do the findings give the --host local hint and the skip reason where the board entry asks for them?"
  - "Host naming: do all outputs that carry a tier run's result into gate findings (summary line, failure report, vet and copies runs, rerun logs) name the host correctly, and do all readers of TierSummaryLine and the failure-report header, in Go code and in docs or stencils quoting the line's form, still hold with the added text?"
  - "farmwire.RunEnv and farmkit.SkipInsideFarmRun: does the variable reach every command of a farm run and no other, can it leak into or be stripped from nested runs, and do the docs the repository's rules name for a new environment variable and testkit helper land in this diff?"
  - "_lym/landing/summary.md against the diff: check its claims about report parsers, the skip forms the repository's tests print, and the Merge danger door and blast radius."
---
Seeded from the board entry under the decision record's `## Goal` and the diff over the review range.
No round has been judged, so these are places to look and carry no verdict.
