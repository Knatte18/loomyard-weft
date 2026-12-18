## Goal

```markdown
## Seen

On 2026-12-18 at 09:20:56 the kernel's memory cgroup OOM killer killed the prime's dobby (pid 3549189),
together with three of its `lym batten run` children.
The cgroup was `app.slice/lym-pane-3711678.scope`, the orch's pane scope, whose `memory.max` is 8 GiB.
The dobby had been started from the orch's pane, so it, and every `lym batten run` it spawns at about 300 MB each,
counted against the orch pane's cap.
With ten runs going, the scope reached its cap, and the orch session was relaunched in the same second.

Nothing started the dobby again.
For 2h20m the runs already going landed on their own,
but no landed run was cleared and no released task started, so the queue stood still.
`lym beam status` showed `dobby prime: not running`, and the orch's watcher raised nothing.

`lym beam start` run from the orch's pane put the new dobby in the new orch pane's scope again:
right after it started, that scope held the dobby and twenty `lym batten run` children at 5.4 of 8 GiB.
`lym beam start` warns that it runs in the orch's pane, but only about the account check.

## Idea

- The dobby never runs inside a pane's memory scope.
  However it is started, from the orch's pane or from a host shell, it gets its own scope with a cap sized for its runs.
- When the prime's dobby is gone, lym notices within minutes and starts it again, or mails the orch once.
  That check runs in the orch's watcher, which already runs.
- The dobby's log records why the previous one ended when lym can know it, such as an OOM kill in its scope.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - watcher-reexec-cuts-dobby-start (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
