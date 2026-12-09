## Goal

```markdown
## Seen (2026-12-03)

`implementer-time-breakdown` (`docs/research/implementer-time-breakdown.md`) found that `lym report timing` misreads the implementer phase:

- Its `webster` phase also counts code review and the change description.
  Over seven jacquard runs the reported median was 150.7 min, while the median implementer row was 82.9 min.
- A batch recorded `waiting`, such as `kde-window-placement-build`'s 506 min of waiting on operator probes, counts as active implementer time.

## Idea

`lym report timing` reports code review and the change description apart from the implementer row,
and counts a batch recorded `waiting` as a wait.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-09): This branch's base is the entry's base

Decision: Build the change against the code this branch starts from. Commits on the parent branch or any other branch after this branch's base never overtake or contradict this entry: do not stop for them, and do not read them for the change.

Rationale: The run re-builds this entry from the commit it was written against, and its result is compared with other runs of the same entry.

### Added after Discussion (arbiter, 2026-12-09): The bench record is this run's record

Decision: This run's decision record is the timing-report record the bench put in place in place of the inherited one (sanctioned by the Lym-Record-Replaced trailer of _lym commit 1773982239). Do not restore the dropped entry 'Who runs the bench arms': it belongs to the parent bench task, not to this change. Keep the branch as it stands: the code commit d2cf47a0c on base f9c33bad7 is this row's change; do not reset or fast-forward the branch to e49384891 or any later commit. Finish Darn-Write from that commit: check it against the record, fix only what the record still asks for, and end the row.

Rationale: lym loom validate-discussion now accepts the record, so the stop's cause is gone. Re-adding the bench entry would tell this run to build bench arms, outside its goal, and the record's decision 'This branch's base is the entry's base' already settles the branch question.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
