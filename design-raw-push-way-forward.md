# Refusals still tell a session to run a git push the shell guard refuses

`raw-push-way-forward` · Task · bug, fabric, batten, landing · draft

Depends on: [`gate-no-go-package`](design-gate-no-go-package.md), [`action-runner`](design-action-runner.md), [`action-landing-holds`](design-action-landing-holds.md)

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
