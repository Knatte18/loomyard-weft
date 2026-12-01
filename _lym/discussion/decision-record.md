## Goal

````markdown
Makes Webster's implementer report, `record-batch` and `recover-batch` accept what an agent writes,
lets a parent decision clear a failed batch without a reset, and keeps the implementer to the baseline a card asks for.

## recover-batch still fails create-not-done after the parent recorded --drops-create

### Seen

A Webster batch stays `failed` on a `create-not-done` finding after the parent recorded `--drops-create` for the target, and the run halts blocked (issues #321, #318).

In order (task `cuttings-cell-state-rheology`):

1. `record-batch 01` refused with `create-not-done` on card 3: the Create target no longer resolved because a later commit renamed the test.
   The refusal also warned `2 fork transcripts count toward the batch - expected exactly one; treating as a fork-error-then-re-fork with no intervening record-batch call`.
2. `recover-batch 01` said the batch waits on its parent and named `lym loom decision add --drops-create` as the fix.
3. The parent recorded `--drops-create` and ran `recover-batch 01 --answer "..."`.
4. `recover-batch` refused again with the identical `create-not-done` finding.
   Its way forward was `lym webster reset --to batch-start --batch 01` or `reset --to start`, not the done-check skip the earlier message promised.
5. Webster halted blocked with `escalation-to-human`.
   A later step halted again: `batch 01-rheology-at-state is failed and has had its 2 recoveries, so a Master would only end the run stuck on it`.

A second run shows one cause:
`lym loom decision add --drops-create <target>` accepts a target that matches no Create target of any card and records it without a warning.
The parent dropped `NORCE.Models.Tests#WellboreConfigurationMapperTests.X()` while card 3 spells it `plan:NORCE.Models.Tests#...`.
The recovery then refused on that target and used up the batch's last recovery.
A second drop with the `plan:` prefix was accepted, but nothing re-runs the done-check on the current head, so the only way forward was `lym webster reset --to batch-start`.
That discards every commit of the batch: eight commits, all six cards built, the batch gate passed.

The earlier refusal said that recording the drop makes the done-check skip that target.
So either the recovered batch does not re-read the decision record, the drop's target spelling (the `plan:` prefix, the `#` unit form, the parameter list) is matched differently from the finding's target, or the failed-batch state is checked before the drop is applied.

### Idea

1. Make `--drops-create` refuse, or normalise, a target that matches no card's Create target as the card spells it, and name the closest match.
2. Make `recover-batch` apply a recorded drop before it re-runs the done-check, and have the refusal say when a recorded drop did not match a target and why.
3. Give a terminal-failed batch whose only blocking warning is a done-check finding a verb that re-runs the post-batch checks on the current head without spending a recovery, so a parent decision made after the failure clears it without a reset.
4. Say which transcripts the fork-count warning counted, or drop it when it has no effect on the verdict.

## record-batch refuses a NEEDS_PARENT report with an unquoted need and drops the question

Imported from [issue #320](https://github.com/Knatte18/loomyard/issues/320).

`lym webster record-batch` refused a batch report as malformed YAML, and the NEEDS_PARENT question it carried never reached the parent.

What happened:
the batch agent's report wrote its `need` field as a bare YAML scalar containing `: `.
`record-batch` refused it with:

```
runplan: report _lym/webster/reports/01-rheology-at-state.yaml: yaml: line 3: mapping values are not allowed in this context; way forward: `lym webster recover-batch 1` archives the malformed report and re-drives the batch
```

The batch then needed a recovery run (spending one of the batch's recoveries) only to re-file the same need, quoted.

Why it is abnormal:
the report is written by an agent as free text, and a free-text `need` with a colon is likely.
The refusal discards a question meant for the parent, and the recovery is expensive for a quoting slip.

What to do:
either make the report parser tolerant of a bare scalar in `need`, or have the report-writing guidance and the refusal say to quote free-text fields.
Better still, have `record-batch` reject the report back to the same agent so it can fix the quoting without a full recovery.

Provenance: task `cuttings-cell-state-rheology`; notes `webster-refusal-record-batch.md`, `01-rheology-at-state-recovery.md`.

## webster: implementer report cannot express a changed signature

Imported from [issue #340](https://github.com/Knatte18/loomyard/issues/340).

**What happened:** a plan card declared a function's return types in a form that left its caller unable to reach a value it needed.
The implementer returned a different type instead, and the implementer report's `renames` field cannot express that deviation.

**Why it is abnormal:** a necessary departure from a card's declared signature has no structured place in the report, so later stages may go on trusting the card's declaration.

**What to do:** give the report a field for changed signatures (or a general deviation entry) that later batches and review read.

Provenance: task `fabric-core-add-clone`, notes `11-clone-flow.md`.

## implementer: test baseline taken from new code instead of the old-code run the card asked for

Imported from [issue #343](https://github.com/Knatte18/loomyard/issues/343).

**What happened:** a card asked for literal expected lists in a test to be taken from a run against the old code.
The implementer took them from the new code's output, and checked only the order by reading the old functions.
It reported this deviation.

**Why it is abnormal:** expected values copied from the code under test cannot show that behaviour was preserved.

**What to do:** make the implementer stop or escalate when it will not run the capture a card asks for, or give plans a supported way to capture a baseline from the old code before the change.

Provenance: task `fabric-core-add-clone`, notes `webster-master.md`.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - baseline-stop-needs-parent-unresumable (class design, severity MEDIUM, open in rounds 1)
  - cli-recheck-outcomes-untested (class design, severity MEDIUM, open in rounds 1)
  - failed-attempt-signature-changes-dropped (class design, severity MEDIUM, open in rounds 1)
  - last-failure-clause-text-unasserted (class design, severity MEDIUM, open in rounds 1)
  - merge-danger-door-and-blast-radius (class consistency, severity MEDIUM, open in rounds 1)
  - recheck-error-loses-fingerprint-rebaseline (class design, severity MEDIUM, open in rounds 1)
  - recheck-passes-on-dirty-worktree (class design, severity MEDIUM, open in rounds 1)
  - signature-changes-reach-only-next-batch (class scope, severity MEDIUM, open in rounds 1)
  - weaver-signature-changes-no-reader (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
