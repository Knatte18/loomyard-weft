# Drift-Recheck halts on a renamed test whose check the judge says still applies

`drift-recheck-renamed-test` · Note · bug, drift

Imported from [issue #322](https://github.com/Knatte18/loomyard/issues/322).

The Drift-Recheck decision judge halted a run for a "loosened" test whose renamed successor still asserted the check, by the judge's own wording.

What happened:
after Code-Burler-Fix, Drift-Recheck halted blocked (`escalation-to-human`) with a `decision halt: a test the change loosened has no measured cause` finding.
The test had been renamed and narrowed to a differently named test.
The judge's reason for one of the two findings reads, in part: "the generated-grid warning still prints that description, so the check still applied".
Both findings ended with `No Loosened-Check trailer in the commit messages names this check`.
The way forward offered was a `Loosened-Check:` commit trailer, a revert, or committing the dropped checks in a test, then `lym loom resume`.

Why it is abnormal:
the finding says the dropped assertion is still covered elsewhere, yet it blocks the run for a human.
The check was moved with a rename, so the judge treats a rename plus split as a loosening and requires a trailer a fixer agent was never told to write.
Neither the fixer's prompt nor the earlier Code-Bouncer round surfaced the trailer requirement, so the run reached the end of the code stage before this blocked it.

What to do:
let the judge follow a renamed test and accept an assertion that the same range still makes elsewhere, or have it rule "covered" instead of halting.
If the trailer stays required, tell the fixer and fixer-review prompts about `Loosened-Check:` so the trailer is written when the test is changed, not after the halt.

Provenance: task `cuttings-cell-state-rheology`; note `loom-halt-3.md`.
