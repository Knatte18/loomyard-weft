# Run machinery runs at every level; the orch settles stops as one rule

## What changes

The mechanisms that keep a run moving no longer depend on `beam.autonomy`.
They run at `off`, `halts` and `full` alike, each decided by its own facts and settings.
`stopclass.Settle` takes no level parameter and answers as it answered at `halts` and `full` before.

The settlement-table rows for these mechanisms are removed:

- the arbiter: `budget-accept`, `blocking-escalate`, `hard-cap-extend`, `arbiter-ruling` and `tackler-hand-back`;
- `landing-rerun`;
- the stall chain: `chase`, `nudge-await`, `piecer-start` and the piecer verb rows;
- `knock-off`;
- the autonomy module's steps `autonomy-route`, `answerer-start` and `held-round-hold`;
- `beam-drained` and `file-recurring`.

The run-stop rows `resume`, `decision-add`, `design-question`, `accept-clean`, `accept-held`, `scope-note`, `hold` and `promote-sketch` are removed as well.
Every removed row joins `removedAutonomyRows` in `internal/dobbyengine/autonomycells.go`,
so a cell a hub still holds on one is skipped and blocks no config write.
`held` leaves the verdict set, and every `accept-held` branch in Go is gone,
including the only Go refusal of `lym loom circling accept` over an open BLOCKING finding, a red gate or an unreadable input.
The stall chain is wholly core, so the autonomy module takes no stall.

`contracts/orchrole/orch-role.md` gains a `Settling a run's stops` section in place of the rows.
The orch settles every stop of a run it parents in the operator's place, at every level.
It reports each accept over an open BLOCKING finding, a red gate or an unreadable input, and each hold, in its pane.
Giving a run up (`cancel`) and taking one over (`adopt`) keep their own cells.
A halt stamped `settle: operator` is no stop the orch settles: the run is held for the operator.

### Behaviour at `halts` and `full`

A hub at `halts` that sets none of the keys now sees these run at once:

- the answerer, the nudge, the piecer, the knock-off post and the landing re-run;
- the arbiter's rulings, its escalation of a round past its budget with an open BLOCKING finding, the hard cap's extra round and the tackler's hand-back;
- the hold on a `settle: operator` halt.

A stall that still stands after its second chase is posted to Slack as a knock-off at every level.
The post always goes out, and while the orch's Slack button is off or unreadable the same line also goes to the orch.
`beam.orch_wake_batched` now decides at every level which batchable classes wait for the batched report,
so landings and lym settles go to the batched report instead of waking the orch at once.

A hub at `full` gets one new behaviour:
the arbiter accepts a round past its budget with a green gate and readable inputs whose every open BLOCKING finding the current fixer report defers.
`RuleBudget` in `internal/arbiterstop/budget.go` no longer reads the level, so it opens that accept at `full` as it did at `halts`.

### Operator-only steps

A launch tenter refuses for want of the operator's approval now halts its run as class `operator-step`, and the run is held for the operator:

- `shedengine.RefusalOperatorApproval` is a new refusal kind.
  `refusedStart` in `internal/shuttleengine/tenter.go` marks its error with it, and so does the refusal of a tented start while the hub's host git policy is not approved (`tenting.ErrHostGitNotApproved`).
  The socket probe's refusal and a refusal in the prime carry no mark.
- `Stop.Refusal` is read from the status's `refusal` field in `stopFromStatus` and from a new `refusal` key of the step's error envelope (`internal/shedverbs/step.go`).
- `classOf` gives such a stop `operator-step`, and `decideDrive` hands it back ahead of its hand-over and tackler rules, since no re-step, newer build or tackler gives the approval.
- The knock-off of such a halt carries its way forward whole and uncut, in place of the fixed `reply here with how to settle it`.
  The text is what follows the last `way forward:` of the child status's error, read by `dobbyengine.OperatorStep`.
  It is followed by the commands that lift the hold and resume the run.
- The autonomy module's hold of a `settle: operator` halt runs at every level, and its note names that step.
  The module no longer posts a held line to Slack, since the dobby posts the halt's knock-off.

The pause record's cover keeps the stall chain off the held run, and the dobby's other runs go on.
The user note for such a halt, and the command that closes it, are not part of this change.

### Docs, stencils and pattern text

The arbiter, escalation, gate-hold, chase and run-notice stencils, the piecer and driver templates, `docs/overview.md`,
the orch role files, the heddle glossaries, `PATTERN-autonomy-table` and `PATTERN-autonomy-module` are corrected where they named a removed row.
`internal/dobbyengine/template.yaml` states that these mechanisms run at every level.
A Bouncer row that does not set `blocking_escalates` now defaults it to true at every level (`internal/shedrecipe/entries_bouncer.go`, `contracts/specs/shed-recipe-spec.md`).
A round past its budget with an open BLOCKING finding then escalates to the arbiter on every such row, where it did not before.
`internal/loomengine/reinterpret.go`'s notice for `loom.code.auto_accept: true` says so: such a round escalates unless the perch's row sets `blocking_escalates` to false, as no shipped row does.

## Design decisions

- The Bouncer accepts a clean round past its budget at every level, as before.
  A budget escalation reaches the arbiter only over an open BLOCKING finding, a red gate or an unreadable input.
- A round whose every open BLOCKING finding is deferred, with the accept closed, goes to the run's parent at once.
  The arbiter prompt's budget rules hand it on before the rule that uses the continue,
  while `RuleBudget` leaves the continue open there, as its table rows pin.
  `TestPrompt` in `internal/shedarbiter/prompt_test.go` pins the order of those rules.
- `operator-step` is no transient class: no re-step clears it, so the driver classes it by the refusal kind rather than through `shedtransient`.
- The rows `orch-wake`, `discussion`, `raddle-proposal` and `drift-judge`, whose verdict is a setting, stay for a later change.
  The level `off` still exists, and `internal/autonomyengine` keeps its name.

## To check by hand

- `contracts/orchrole/orch-role.md`: the remaining lines about a held run, a held round and a held agent (outside the `Holding a run` section) should agree with the new `Settling a run's stops` section, under which the orch posts no held line.
- `contracts/orchrole/role-run-calls.md`: the design-question-to-operator route is removed; check that the kept line sending a whole tmux-tier run on a `go` scoper hub to the operator still reads as the one operator route left.
- The `refusal` envelope key and the `operator-step` halt are covered by unit and integration tests only.
  No run was driven against a real tenter refusal.

## Merge danger

**Door:** two-way
**Blast radius:** shed
