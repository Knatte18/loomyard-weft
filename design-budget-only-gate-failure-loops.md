# Budget-only gate failure loops through bounce and review rounds and halts under differing kinds

`budget-only-gate-failure-loops` · Note · bug, gate, burler, landing, shed

Imported from [issue #506](https://github.com/Knatte18/loomyard/issues/506).

## What happened

A gate whose only failure is a test package over its time or cost budget is reported as unmendable ("No rerun or fixer mends it, so the run stops here").
Yet the same failure ends in different halts depending on where it surfaces:

- At `Code-Burler-Fix` it halts at once as `escalation-to-human`.
- After `Code-Burler-Fix` routes back stuck, `Code-Bouncer` re-runs the same gate, hits the same budget finding and halts as `bounce-budget-exhausted`:

```
bounce budget exhausted for Code-Bouncer; Code-Burler-Fix routed here stuck: The verify command's only failures are test packages over their time budget or their cost baseline: .../shuttleengine. No rerun or fixer mends it, so the run stops here
```

- At `Finalize` a landing stop with the same cause says "so no rerun or fixer runs" and names a way forward to "send the run back", with no verb for it.

One run (peer-service-pairing) went through three halts on the same `farmlive` finding (`loom-halt.md`, `loom-halt-2.md`, `loom-halt-3.md`), each after a full review and fix round.
History of the third: `Code-Burler-Fix / stuck` -> `Code-Bouncer / awaiting` -> `Code-Bouncer / stuck / routed to Code-Burler-Review` -> `Code-Burler-Review` -> `Code-Burler-Fix / stuck`.

Every failing gate output also ended with an unrelated demand appended to the failure report:

```
This round's own fixer report (_lym/reviews/code/round-1-fixer-report.md) was written before this gate ran. Rewrite it to reflect the repair you are about to make.
```

That line asks for a repair that the budget-only failure cannot use.

## Why it is abnormal

A failure the gate already classes as unmendable by a fixer is sent through the bounce and review loop anyway.
Each pass spends a review and fix round and a bounce budget, then ends in a halt that needs the same human decision (cut tests or `lym gate baseline raise`).
The halt kind also differs for one cause, so the driver cannot tell them apart by kind.

## What to do

When the gate classes the failure as budget-only, stop the loop at the first sighting with one halt kind, before any bounce or review round is spent.
Leave the fixer-report rewrite demand out of a failure no fixer repairs.
Make the Finalize way forward name the verb that returns the run.

Provenance: peer-service-pairing/loom-halt.md, peer-service-pairing/loom-halt-2.md, peer-service-pairing/loom-halt-3.md, triage-line-undelivered/loom-halt.md, burler-fix-rerun-no-review/loom-halt.md, halt-note-flattens-stop-report/loom-halt.md
