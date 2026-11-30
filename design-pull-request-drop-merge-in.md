# Drop merge-in from the settable beam.pull_request values

`pull-request-drop-merge-in` · Task · enhancement, config, landing · draft

## Seen

`beam.pull_request` accepts `merge-in` as a settable value (`internal/beamsetting/beamsetting.go`, `PullRequestValues()`), beside `review`, `off` and `trail`.
It lands without squash.

## Operator decision (2026-11-30)

`merge-in` was never approved and goes as a setting:

- LoomYard never merges without squash, and the operator never asked for it.
- It cannot be set together with `trail`, so it clashes with the values that are kept.

## Idea

Remove `merge-in` from the values a user can set in any config layer, and refuse it with a message naming the kept values.
Keep the true merge internal, for the merge task of `lym beam merge-parent` only, where dropping it would make the beam's pull request conflict again.
A config that holds `merge-in` today is reported by `lym config reconcile`.
