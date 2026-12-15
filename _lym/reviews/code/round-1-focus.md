---
round: 1
focus:
  - "internal/gitexec/freeze.go and cmd/lym/farm.go: does the farm server really opt out of the `lym tenter freeze` route on every git path it uses, including paths reached through gatecli and gaterun? Does the opt-out leave non-farm callers' freeze routing unchanged?"
  - "internal/gaterun/strayfiles.go and attempt.go: does a failed untracked-files listing now fail or warn visibly instead of skipping at Info? Check each caller of UntrackedFiles and every branch where the error is dropped or logged low."
  - "The decision record's Idea has two parts, confirming the cause first and then the fix. Does the diff or its commit messages show the cause was confirmed, and does the fix address that cause rather than a symptom?"
  - "internal/gitexec/freeze_linux_test.go, internal/gatecli/strayfiles_integration_test.go, tierrun_test.go: do the changed tests still check what their names say, and does a test fail without the fix? Check for loosened assertions and for tests added beyond what the change needs."
  - "pattern/PATTERN-gitrepo-client-boundary.md and the doc.go changes: do the declared PATTERN and doc changes match the code that landed?"
  - "internal/gatecli/tierrun.go and farmroute.go: do the signature and behaviour changes reach every call site, test helpers included? Check comment conventions and the new tenterkit helper."
---

Seed focus for round 1. The decision record has an empty Scope, Decisions and Acceptance criteria, so the Goal section is the answer key.
