---
round: 1
focus:
  - "docs/research/reed/typing-lag/typinglag_linux_test.go: after the #() job assertion and reed_no_jobs are gone, does any comment, log filter or helper left in the file still describe or look for the old job-based status bar (for example the childStarts field comment naming status jobs, and the `show-options -g` log filter on `@lym_` options ending in `_command`)? Settle each against what reed pins today."
  - "docs/research/reed/typing-lag/typinglag_linux_test.go: the test comment now says each reed case draws the status bar as reed pins it, and nothing asserts anything about that bar any more. Does the bar the test measures actually carry the content the watchdog pushes in this fixture (hubforge hub, `reed add`, `reed attach`), and do the remaining comments claim only what the code checks?"
  - "The `//lym:only darn-write finalize` marker: verify from the code that reads the marker and the finalize gate key that this makes the finalize run execute TestTypingLag, and that no other skip list for this key still excludes it (the decision record's Goal asks for the test to guard again). Also settle what tier, host and prerequisites that run has (tmux, /dev/ptmx, lym binary build), whether a skip there would pass silently, and how the new comment's claim about running before landing holds up."
  - "docs/research/reed/typing-lag/report.md and docs/research/neve-gate-parallelism-bench.md: the report names the test, lists the reed_no_jobs case and its figures, and describes how to run it. Does any statement there present the current test as still having what this diff removed, or does it read as a dated record of the measured run?"
  - "Commit message of c3b255c67: check its claims (the bar runs no `#()` job by design, the case is dropped, the test now also runs before a change lands, the Root-Cause line) against the code and commit 59ce71b62 and TestStatusFormats_RunNoJob."
  - "Is the rewritten TestTypingLag shown to pass on this tree? Look at whether the change's own tier 2 test was run, since it was failing before and its remaining body past the removed assertion had not been reached by a failing run."
---

Seed focus for round 1. The diff is one commit touching one test file; the entries cover leftovers of the removed case, the finalize marker, and the documents and claims around it.
