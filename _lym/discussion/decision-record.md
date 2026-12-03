## Goal

```markdown
Darn bundle of instruction changes (operator, 2026-12-03: mix everything together for fewer runs).

# Part: full-auto-orch-releases

### Seen (2026-12-03)

Under `beam.autonomy: full` the orch still put the dobby's bug triage (B1, B2, B3) to the operator and waited for a release.
The operator: "If you are in full auto, everything should happen in full auto. If you stop and ask for approval, it is not full auto."
The board policy holds that only the operator promotes and releases a task, and the role's full-autonomy rules do not lift that.

### Idea

Under `full`, the orch triages the dobby's bug notes and promotes and releases them as darn tasks itself,
bundling by package as the board policy says, and reports what it released afterwards.
The board policy and the orch's full-autonomy role say so, and the dobby's triage notice under `full` asks the orch to release, not to propose.
Larger calls stay with the operator: motif or project work, design choices, and anything a severe halt covers.


## From issue #375

Imported from [issue #375](https://github.com/Knatte18/loomyard/issues/375).

## What happened

A task measured test times before and after a change.
The planned timed runs did not pin a host, so `beam.gate_host: auto` sent two of the three runs to the farm host.
They had to be redone on the local machine.

## Why it is abnormal

Timings taken on different hosts cannot be compared, and nothing in the writer's instructions for measurement calls asks for a host pin.
The mistake costs a repeat of the timed runs.

## What to do

State in the writer's instructions for measurement calls that every timed gate call passes `--host local`,
or names one host for all the runs being compared.

Provenance: task `fabric-redesign-measure`, note `Darn-Write.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - board-policy-notes-rules-unscoped (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
