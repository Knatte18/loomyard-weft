## Goal

```markdown
Imported from [issue #408](https://github.com/Knatte18/loomyard/issues/408).

A burler fixing a round-1 code review was told, for finding F8, to use a per-test time for each own-hub case the change removed.
No gate log or remeasure report held such a time for most of those cases.
The agent could name a measured cause for one check only and deferred the rest in its report.

This is abnormal: the review instructions cite data the gate and remeasure outputs do not produce, so the fixer cannot follow them.
Either the gate log or the remeasure report should record per-test times, or the review finding should stop citing them.

Provenance: task ts-loomcli; note burler-code-r1.md.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): No test seam: the fix is rubric prose only

Decision: The fix changes only the Loosened checks bullet of contracts/stencils/loom/loom-rubric-code-review.md (c9dbca67c); no test is added, and the bug task's red-first test is waived.

Rationale: A removed case's per-test time exists only in a run of the review base, which the fixer never runs; a test asserting rubric prose would itself be a test-economy finding under that rubric.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
