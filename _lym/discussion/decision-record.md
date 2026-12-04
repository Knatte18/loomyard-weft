## Goal

```markdown
## Seen (2026-12-04, closed-area)

The project `closed-area` says in its body that it is parked: no member is released or worked until the operator boots a Landlock ABI 9 kernel and the probe passes.
On 2026-12-03 at 17:52Z the orch released its member `area-seccomp-core` all the same, with no reason in the event, and the run started.
The park lived only in prose, so nothing in lym stopped the release.

## Idea

A board entry, a project or a task, carries a `parked` field with the operator's reason, set and cleared only by the operator.
`set-status` refuses to release a parked entry or a member of a parked project, naming the reason;
dobby starts no run for one, and full auto's release of buildable notes skips them.
`lym board list --text` shows the park on the row.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - front-task-escapes-parked-project (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
