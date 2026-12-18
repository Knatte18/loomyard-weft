# Landing and bounce gates halt runs on cost-baseline budget findings for packages the change may not touch

`budget-findings-halt-landing` · Note · bug, gate, landing, burler, farm

Depends on: [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md)

Imported from [issue #499](https://github.com/Knatte18/loomyard/issues/499).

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
- The measure is CPU seconds on the shared farm machine while several runs gate at once; the overshoot ratios (up to 2x) and the changing package set between landings of one run look like load noise, not a cost the change raised.
- Landing-gate stops name packages unrelated to the run's change (`battencli`, `beamcli`, `fabriccli` in a run about other work), so the run is blocked for a cost it did not cause.
- The bounce loop spends a review round and a fixer round before halting on a finding the gate itself says no fixer can mend.

What to do:
- Decide whether the budget check should compare against a load-normalised or repeated measurement, or retry once on the farm before a finding blocks a landing.
- Route a budget-only gate failure straight to the halt, not through Code-Burler-Review and Code-Burler-Fix.
- Do not block landing on packages whose files the run did not change.

Provenance: account-cap-after-quota-reset/loom-halt.md, hubforge-batten-beam-board-fab/loom-halt.md, raddle-approval-twice-to-orch/loom-halt.md, scoper-none-silent-nested-module/loom-halt.md, stencil-shared-run-calls/loom-halt.md, stencil-shared-run-calls/loom-halt-2.md, stencil-shared-run-calls/loom-halt-3.md