---
round: 1
ledger:
  - key: any-key-fallback-mirror-lockout
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-cause-claims-contradict-run-log
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: holder-without-recent-run-reads-free
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: package-doc-overstates-age-bound
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 reviewed the one-day bound on the chooser's run history.
The review holds that the bound addresses the stale-figure cause of the early local picks.

- `any-key-fallback-mirror-lockout` (F1): under the bound, a host with too few recent runs of a key takes its short runs of other keys before the other host's figure of the same key.
  This misweighs a whole run here and understates the farm's lease `ExpectedSeconds`.
- `summary-cause-claims-contradict-run-log` (F2): the change description's Cause section, and the retention claim in a commit message, disagree with the run records.
- `holder-without-recent-run-reads-free` (F3): a holder or waiter of a tier with no recent run gets a zero run time.
- `package-doc-overstates-age-bound` (F4): the package doc says an old-setup figure cannot keep runs off a host, though it can for up to a day.
