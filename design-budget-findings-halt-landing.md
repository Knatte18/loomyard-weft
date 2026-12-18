# Landing and bounce gates halt runs on cost-baseline budget findings for packages the change may not touch

`budget-findings-halt-landing` · Task · bug, gate, landing, burler, farm, shed

Depends on: [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md), [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md), [`burler-fix-gate-no-comment-lint`](design-burler-fix-gate-no-comment-lint.md)

Imported from [issue #499](https://github.com/Knatte18/loomyard/issues/499).

## Built (commit 3c99af8d3, task landing-cpu-baseline-noise-stops)

- A CPU time still past its allowance in a re-run no longer fails the run when other work kept at least half the machine's CPU time busy around the re-run; it passes with a notice and is listed as `cost_unconfirmed`.
- A CPU rise re-run on another machine is judged against that machine's CPU baseline.
- A cost finding prints measured and allowed figures with enough decimals, and the budget line gains a `tests changed:` clause naming the packages of its findings whose test or fixture files the change edits.
- Count rises (processes, git calls, tmux servers, sleep seconds) still fail on a loaded host, and wall-time budgets are judged as before.

## Still open

What happened: five runs in one reflection window halted on budget findings of the test gate, not on a test failure.
Two shapes:
- Code-Bouncer halted `bounce-budget-exhausted` after the loop Code-Bouncer -> Code-Burler-Review -> Code-Burler-Fix -> Code-Bouncer ran, though the gate said "No rerun or fixer mends it".
- Finalize halted `escalation-to-human` with "landing stop: landing gate's only failures are test packages over their time budget or their cost baseline" after merging `main`, naming packages such as battencli, beamcli, boardengine, fabriccli, gatecli, viewcli, loomcli, shedarbiter, contracts/stencils.

Evidence quoted from the notes:
`gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine rose past its cost baseline on septim: CPU seconds 14.0 over a baseline of 9.0 and 13.4 allowed`
`gate test: budget finding: tier1 github.com/Knatte18/loomyard/contracts/stencils rose past its cost baseline on septim: CPU seconds 3.5 over a baseline of 1.6 and 2.6 allowed`
`gate test: budget finding: tier1 github.com/Knatte/loomyard/internal/loomengine rose past its cost baseline on septim: CPU seconds 4.6 over a baseline of 2.9 and 4.3 allowed`
The same package (`contracts/stencils`) tripped on two different runs, and one run (stencil-shared-run-calls) hit the landing stop three times with a different package set each time (verify-9, verify-13, verify-15), after Finalize had already passed Code-Bouncer.

Why abnormal:
- Landing-gate stops name packages unrelated to the run's change (`battencli`, `beamcli`, `fabriccli` in a run about other work), so the run is blocked for a cost it did not cause.
- The bounce loop spends a review round and a fixer round before halting on a finding the gate itself says no fixer can mend.

What to do (the load-noise part is built; check what remains against the code):
- Route a budget-only gate failure straight to the halt, not through Code-Burler-Review and Code-Burler-Fix.
- Do not block landing on packages whose files the run did not change.

Provenance: account-cap-after-quota-reset/loom-halt.md, hubforge-batten-beam-board-fab/loom-halt.md, raddle-approval-twice-to-orch/loom-halt.md, scoper-none-silent-nested-module/loom-halt.md, stencil-shared-run-calls/loom-halt.md, stencil-shared-run-calls/loom-halt-2.md, stencil-shared-run-calls/loom-halt-3.md

## Also from issue #506 (folded note budget-only-gate-failure-loops)

One cause ends in three halt kinds, depending on where it surfaces:
`escalation-to-human` at Code-Burler-Fix, `bounce-budget-exhausted` at Code-Bouncer after a stuck fix routes back, and a landing stop at Finalize.
peer-service-pairing halted three times on the same `farmlive` finding, each after a full review and fix round.
Every failing gate output also appended the demand to rewrite this round's fixer report, which a budget-only failure cannot use.

What to do, beside the points above:
- Stop at the first sighting of a budget-only failure with one halt kind, before any bounce or review round is spent.
- Leave the fixer-report rewrite demand out of a failure no fixer repairs.
- Make the Finalize way forward name the verb that returns the run, such as `lym gate baseline raise` then `lym loom goto --to Finalize`.

Provenance: peer-service-pairing/loom-halt.md, peer-service-pairing/loom-halt-2.md, peer-service-pairing/loom-halt-3.md, triage-line-undelivered/loom-halt.md, burler-fix-rerun-no-review/loom-halt.md, halt-note-flattens-stop-report/loom-halt.md
