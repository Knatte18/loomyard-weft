---
round: 1
focus:
  - "Resume after a terminal halt (internal/shedadapters/burlerfix.go, fixedExit and Call's highest-complete-unjudged branch): the kept round is handed to the Bouncer with no fixer gate re-run. Settle whether the verify check is ever run again before the segment can settle, separately for a cost-baseline stop and for an unjudged stop (no test judged the tree, e.g. a runner crash or memory pressure), and whether the halt's reason tells the parent the truth about what a resume does."
  - "Resume paths other than the in-process one the test drives: follow shedengine's handling of a Stuck with Halt and Path through `lym loom resume` and `lym shed goto --to Code-Burler-Review` or the fix row, and settle whether each leaves the kept round usable (no refusal, no duplicate or lost round, no bounce counted). Include the skipped-fix and resumed-live-fixer entries to fixedExit."
  - "Which stops reach this path: fixedExit reads `GateOutcome.Reason` as the terminal marker. Enumerate every Terminal producer a fix row's gate spec can hold (verifygate, websterengine, drift and others) and settle whether each one's first findings paragraph, as cut by terminalGateStop, states the stop and its way forward, with package and measured and allowed counts for a cost baseline. Compare against the real verifyFailureFindings output, not the test's synthetic string."
  - "Scope against the record's Idea, halt at once instead of rerunning review and fix: settle whether another row or half that runs the same verify check (the review side, other fix seats, multillm chair, weaver) still treats a terminal cost-baseline stop as an exhausted gate and sends it into further rounds."
  - "Scope against the record's Idea, every halt's way forward names the verb that serves the run's recipe: _lym/landing/summary.md leaves this to a follow-up while the decision record holds no decision deferring it. Settle whether the diff delivers it, and whether the refusals in burlerfix.go reachable in a batten run still name a verb that run refuses."
  - "Claims of agreement: check doc.go, the BurlerFixProducer, Call and fixedExit comments and the change description against the code, and whether other documents or stencils that describe what a failed fix-row gate does now disagree."
---

Seed focus for the single commit eb08f56a2, which changes burlerfix.go, its test and the package doc.
The decision record was written from the board entry with an empty Decisions section, so the Idea text is the answer key.
