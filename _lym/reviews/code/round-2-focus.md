---
round: 2
focus:
  - "internal/fabricengine/warpforward.go, HeadOnOrigin: does any tracking-ref path spell the \"refs/remotes/\" prefix as a literal instead of the package's originRefPrefix constant (declared in internal/fabricengine/replay.go)?"
  - "internal/landingshed/fixerrun.go, spentGateOf: when the verify log holds a failure report listing only a lint run and no tier or build summary line, does the spent halt still send the reader to fix the failure on the task branch rather than to a config cause?"
  - "internal/battenshed/land.go, deploy: when a deploy fails, runs again after the push, and fails again, does the Stuck reason name the log of the deploy whose result it reports, and does each deploy keep its own log?"
  - "internal/landingshed/fixer.go FailureRecordPath comment and the comment near the failing-gate record write in internal/landingshed/finalize.go: do they match a verify that writes no record removing the earlier one?"
  - "docs/overview.md, the Land row: does it name the push request, the wait for origin to hold the landed tip with its bound, and the single deploy retry, matching internal/battenshed/doc.go?"
---

Each entry names a site the round-1 findings touched, for the reviewer to check against the code as it stands.
