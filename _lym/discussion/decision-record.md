## Goal

```markdown
## What was seen

`run-agents-push-through-lym` (`cba53f339`) added a `push` shell guard that refuses `git push` in every session lym launches without `AllowPush`.
Several refusals and ways forward still name a raw `git push`, so an agent that follows one is refused by the guard.
The landing's own change description says they were left unchanged.

Found with a search for `git push` and `push origin` in `internal/`:

- `internal/fabriccore/failedpush.go`: the push step for a prime's code branch, and the way forward after a rewound branch
- `internal/fabriccore/seedpush.go` and `internal/fabriccore/teardownjob.go`
- `internal/battencli/readoptstop.go`
- `internal/fabricengine/destroy.go`, `internal/fabricengine/remoteleftover.go` and `internal/fabricengine/cleanupremotewarp.go`
- `internal/runpusher/parentseams.go`

## Idea

Go through each text and settle who can meet it.

- Where an agent in a guarded session can meet it, name a `lym` verb that does the step.
  Where no verb does it, say that the step is the orch's or the operator's.
- Where only the orch or the operator meets it, the raw command may stay, since the guard exempts the orch
  and does not touch the operator's own shell.

Do not loosen the guard: a raw push passes no check for secret files.
`pattern/PATTERN-refusal-way-forward.md` holds the rules for a way forward.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - archive-tag-raw-push-before-rerun (class scope, severity MEDIUM, open in rounds 1)
  - leftover-task-branch-omits-cleanup-verb (class scope, severity MEDIUM, open in rounds 1)
  - orch-role-forbids-prime-code-push (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
