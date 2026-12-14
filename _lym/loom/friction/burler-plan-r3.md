# Fixing the round 3 plan review of farm-release-swap

`lym loom insert-card` (and `remove-card`) rewrites card references in done cards and in the overview outside the Card Index,
and `lym loom validate-plan` then refuses those edits as `done-card-edited` and `overview-frame-edited`.
Inserting a follow-up card ahead of unstarted cards therefore needs every rewritten reference restored by hand.
Appending the card at the end avoids it, which the review's `fix` key did not foresee.
