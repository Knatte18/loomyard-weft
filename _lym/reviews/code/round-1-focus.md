---
round: 1
focus:
  - "`internal/dobbyengine/triage.go` `triageLine`: the line's wording changed; check every consumer and test that matches the old `bug notes for triage:` text or `triageLinePrefix` output still agrees, and that the orch's autonomy rules still key on the line's opening."
  - "`internal/creelengine/slackpost.go` `slackKindPhrases`: the orch's `[operator] released <slug>:` line must parse to the slug; check the phrase order cannot shadow or be shadowed by another kind (`held`, `merge ready`) and that docs naming the kind list (doc comments, Slack relay docs, `docs/overview.md`) carry `released`."
  - "`contracts/orchrole/role-autonomy.md` against `internal/heddleengine/board-policy.md`: the full-autonomy exception to the operator-only release rule must not contradict any other rule in either file (the go-ahead rule, `Reaching Slack`, the severe-halt limits), and motif or project work must stay with the operator."
  - "`contracts/stencils/darn/darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md`: the host-pin sentence must sit in the measurement-calls step of both and match the issue's ask (`--host local`, or one host for all compared runs); check `measureOneHost` in `internal/darnengine/spec_test.go` against the Test economy bullet, since it asserts static stencil prose."
  - "Names of the tooling: repository docs and comments the diff adds, such as the `doc.go` and `triage.go` comment lines, must not name the tooling that wrote the change."
  - "Change description `_lym/landing/summary.md`: check its claims and its `## Merge danger` door and blast radius against the diff, which changes a line format the Slack relay's parser reads."
---

Seeded from the decision record's two parts: the full-autonomy release rule across dobby, orch role, board policy and Slack parser, and the host pin in the darn writer's stencils.
