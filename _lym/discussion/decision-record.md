## Goal

````markdown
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
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - budget-halt-names-stale-routed-stuck (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
