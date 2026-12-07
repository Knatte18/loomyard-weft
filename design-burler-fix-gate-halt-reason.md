# Bounce-budget halt hides the failed Code-Burler-Fix gate behind it

`burler-fix-gate-halt-reason` · Task · bug, shed, burler · running · Code-Burler-Review

Imported from [issue #422](https://github.com/Knatte18/loomyard/issues/422).

## What happened

The `Code-Burler-Fix` gate failed, and the row returned `stuck` and routed to `Code-Bouncer`.
`Code-Bouncer` found round 1 seeded with no report and halted the run:

```
level=WARN msg="shedadapters: burler fix's gate did not pass" producer=Code-Burler-Fix engine=burler-fix round=1 attempts=1
level=INFO msg="shed: step done" producer=Code-Burler-Fix outcome=stuck state=running next=Code-Bouncer reason=""
level=WARN msg="shedadapters: bouncer segment already seeded; round producer returned no report" producer=Code-Bouncer engine=bouncer round=1
level=INFO msg="shed: step done" producer=Code-Bouncer outcome=stuck state=blocked next=Code-Bouncer reason="bounce budget exhausted for Code-Bouncer; way forward: run \"lym loom resume\" in the task worktree: ..."
```

## Why it is abnormal

The halt reason and the halt note name only the spent bounce budget, never the failed gate that caused it.
The `Code-Burler-Fix` step records an empty reason, so a parent has to search the traces to learn what stopped the run.
"Round producer returned no report" also misleads: the fixer had written its report, and the report was set aside under a timestamped name after the gate failed.

## What to do

Give the `Code-Burler-Fix` `stuck` outcome a reason that names the gate failure and its log,
and carry that reason into the `Code-Bouncer` halt.

Provenance: task `typescript-scope-row`, note `loom-halt.md`.
