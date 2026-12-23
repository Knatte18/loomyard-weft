# Refuse plain git push by a run's agents, since lym pushes their commits with the secret check

`run-agents-push-through-lym` · Task · enhancement, process, stencil, fabric · draft

Depends on: [`secret-files-in-code-commits`](design-secret-files-in-code-commits.md), [`peer-join-and-roles`](design-peer-join-and-roles.md), [`code-review-skips-description`](design-code-review-skips-description.md)

## Seen

lym's own push paths refuse a code commit that adds a secret file, since `secret-files-in-code-commits`.
A run's agent can still push its worktree's commits with plain `git push`, which passes no lym check:
`edit-directive.md` of both engines, under `contracts/stencils/engine/`, allows it.
In a public repository a secret pushed that way is out before any review.

## Idea

Take the push away from a run's agents, since lym pushes their commits anyway:

- Drop the two sentences on pushing from both `edit-directive.md` files, and say that lym pushes the commits.
- Refuse `git push` in the sessions of a run through a row of `internal/shellguard`,
  reusing the reading of a git push command that `internal/shellguard/publish.go` has.
  The refusal says that lym pushes the commits by itself.
- Leave the orch, which pushes its own branch by hand, and the operator's own shell as they are.
- Install no git hook.

## To check

Find any role of a run whose stencil needs a push of its own, such as a pull request's fixer, and give it a lym push that runs the check.
