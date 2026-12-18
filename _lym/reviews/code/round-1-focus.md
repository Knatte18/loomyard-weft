---
round: 1
focus:
  - "lymnet/farmserve/scheduler.go and trim.go: does the continuous trim ever remove a cache file that a granted (running) build reads? Check how 'what no granted run uses' is computed and whether it races with new grants."
  - "lymnet/farmserve/scheduler.go: is the lower mark (80 % of the bound) implemented as the answer key says, and does the hold at the bound still apply only when the trim cannot keep up? Check for double-trim starts, trim running while the scheduler lock is held, and a stuck state if a trim fails."
  - "internal/gateslot/chooser.go: does the local estimate scale by host load or by past overrun as the record asks? Check the load source, division by zero or missing data, whether the scaling can only raise the estimate, and whether the farm estimate path is unchanged."
  - "internal/gateslot/chooser_test.go, lymnet/farmserve/scheduler_test.go, trim_test.go, trim_unix_test.go: do the tests exercise the changed paths (loaded host picks the farm; trim starts at the lower mark with runs active) and still check what their names say? Is any test unrun or platform-gated so it never runs?"
  - "internal/gatecli/farmroute.go, farmserve/golang.go, ramroot.go and the doc.go files: do the one-line changes match the new behavior, and do the docs and comments state what the code now does?"
---

Seed focus for round 1: the diff covers the two faults named in the record's Idea (load-blind local estimate, and the farm's trim held until no run holds slots). The record has empty Scope, Decisions and Acceptance sections, so the Idea text is the answer key.
