## Goal

````markdown
Two faults in how a run halts on its gate, each checked against `main` at `744b87345`.
Imported from issues [#555](https://github.com/Knatte18/loomyard/issues/555) and [#562](https://github.com/Knatte18/loomyard/issues/562).

## A farm with no verdict halts the run for a human (#555)

Runs halted `blocked` at `Darn-Write` and at `Code-Burler-Fix` because the farm gave no verdict:

```
gate test: the call's host is farm, and no listed peer can take tier1: the peer <peer>: no farm is connected to the farm listener
```

Fixed already: the landing gate waits out a farm outage, `farm-first` falls back to the caller's machine, and a toolchain crash is re-run.
Still open: under `gate_host: farm`, `Darn-Write` and `Code-Burler-Fix` stop at once on an unjudged farm result.

To do: let the driver wait until the farm takes runs and run the gate again by itself, within a bound, before it escalates.

## The budget halt reason is cut off and gives two ways forward (#562)

- A budget finding in the reason is cut with `...` in the middle of a figure or a word (`capLine` in `internal/gatecli/failurereport.go` is the likely cause).
  Keep each finding whole, or cut at a clause boundary and name the log that holds the rest.
- `Darn-Write` appends `darnResumeWayForward` to a reason that already ends in the gate's way forward,
  so it reads as two, the second stranded behind a `;`.
  Give the reason one way forward.

`ef0b80b14` changed only the `Code-Burler-Fix` halt reason.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - verify-budget-counts-farm-pauses (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
