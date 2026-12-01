## Goal

````markdown
Removes Drift halts that need no human:
Drift-Recheck follows a renamed test, a slow capture child is retried and reaped, and `lym drift amend` is admitted while Darn-Write is stuck.

## Drift-Recheck halts on a renamed test whose check the judge says still applies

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

## Drift baseline capture child misses 30s start window and outlives the halt

Imported from [issue #358](https://github.com/Knatte18/loomyard/issues/358).

The Drift-Baseline baseline capture halted the run as `blocked` (anomaly `escalation-to-human`) because the capture child did not record its start within 30s:

```
drift capture halt: drift defer halt: the baseline capture did not start: drift: the capture child did not record its start within 30s; its log is _lym/drift/logs/capture-child-<stamp>.log; way forward: lym loom resume to capture again, or lym drift defer followed by lym loom resume to go on with regression deferred
```

The halt was at 2026-11-30T20:31:11Z.
After `lym loom resume` the row went `goto` at 20:31:36Z, then `done` at 20:32:04Z, and the run reached Drift-Await.

The capture child that missed the 30s window was not stopped.
It started later and ended with this error, logged at 2026-11-30T20:32:39Z, about 90s after the halt:

```
{"error":"drift capture refused: the run is at Drift-Await (running), and a main capture runs only at Drift-Baseline or at a Drift-Await halt; way forward: run lym drift capture at a Drift-Await halt or at a Drift-Baseline capture halt, which lym loom status shows","ok":false}
time=2026-11-30T21:32:39.567+01:00 level=WARN msg="drift: the capture child ended with an error" trace=1d4fb132c328cea9 error="drift capture refused: ..."
```

Why this is abnormal:

- The 30s start window is shorter than the child's real start latency here, so a healthy but slow start halts the run and needs a human `lym loom resume`.
- The abandoned child stays alive after the halt.
  It reached its own capture only after the resumed run had moved on, and the refusal shows it would otherwise have raced the resumed capture.

What to do:

- Stop or reap the capture child when the start window expires, so a stale child cannot act after a resume.
- Investigate why the child took over 30s to record its start, and either widen the window or retry the start once before halting.

Provenance: task `fluidbox-friction-forms`, from `loom-halt.md` (child log excerpt from `_lym/drift/logs/capture-child-20261130T203041.255Z.log`).

## Darn-Write stuck after gate attempts never admits lym drift amend

Imported from [issue #349](https://github.com/Knatte18/loomyard/issues/349).

A darn run's Darn-Write gate failed on drift findings caused by a merged parent commit, not by the change. Dobby reported 'halted; child blocked at Darn-Write; gate did not pass after 3 attempts'. Within seconds lym loom status read state running, activity now Darn-Write, last 'Darn-Write -> stuck', and the writer was re-invoked. lym drift amend <slug> --entries <file> keeps refusing with 'Darn-Write is running, and amend is admitted only at its halt', also after lym batten pause <slug> from the beam (batten paused at Run-Shed, child still running at Darn-Write). The writer keeps re-running the gate with the same findings, so the parent has no window to amend: the drift amendment the halt asks for is unreachable. Expected: the stuck row stays blocked (or a batten pause holds it blocked) until the parent amends and resumes.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - queue-wait-paths-untested (class design, severity MEDIUM, open in rounds 1)
  - start-window-ignores-queue-left-before-expiry (class design, severity MEDIUM, open in rounds 1)
  - status-spec-missing-gate-parent-cause (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
