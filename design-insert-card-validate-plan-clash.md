# loom insert-card and remove-card edits are refused by validate-plan

`insert-card-validate-plan-clash` · Task · bug, loom, parsers · draft

Depends on: [`card-gate-names-deleted-package`](design-card-gate-names-deleted-package.md)

Imported from [issue #467](https://github.com/Knatte18/loomyard/issues/467).

`lym loom insert-card` and `lym loom remove-card` rewrite card references that `lym loom validate-plan` then refuses.

What happened: a plan reviewer fixing round 3 of a plan found that inserting a follow-up card ahead of unstarted cards
rewrites card references in done cards and in the overview outside the Card Index.
`lym loom validate-plan` then refuses those edits as `done-card-edited` and `overview-frame-edited`.
The agent's note:

> `lym loom insert-card` (and `remove-card`) rewrites card references in done cards and in the overview outside the Card Index,
> and `lym loom validate-plan` then refuses those edits as `done-card-edited` and `overview-frame-edited`.
> Inserting a follow-up card ahead of unstarted cards therefore needs every rewritten reference restored by hand.
> Appending the card at the end avoids it, which the review's `fix` key did not foresee.

Why it is abnormal: the verb that renumbers cards produces a plan that the plan validator rejects, so the two disagree about which edits are legitimate.

What to do: make `insert-card` and `remove-card` leave references the validator protects untouched, or teach `validate-plan` to accept the renumbering these verbs make.
Alternatively, have the verbs refuse a mid-plan insert up front and say that appending avoids the problem.

Provenance: farm-release-swap/burler-plan-r3.md
