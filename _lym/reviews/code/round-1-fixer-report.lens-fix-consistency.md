Task: check that the fix's change set agrees with the text around it, and look for twins of changed text that were left unchanged.

- LOW: the F5 overclaim survives in two places the fix left unchanged.
  - Changed text: F5 narrowed `internal/landingshed/doc.go:95` and the Late arrival bullet in `pattern/PATTERN-landing.md` to "the first gate it runs after each take of its batch".
  - Stale twins: `docs/overview.md`, in the Finalize paragraph near line 1670, and `contracts/orchrole/role-landing-halts.md:13` both still say "A run that joins the queue within `landing.batch_restart_min` of the start of the holder's gate stops that gate".
  - Evidence: the review's F5 premise is that `gateWatched` consumes `fz.join.watch` on its first call, so a rebuild gate or bisection gate inside `leadBatch` runs unmarked and unwatched. A run that joins during one of those gates does not stop it, which contradicts both unchanged sentences.
  - Fix: reword both to say the first gate after each take of the batch, as in F5.

Nothing else disagrees. The F1 head-follow is stated in `gateWatched`'s doc. The F6, F7 and F8 wording matches `internal/landingqueue/doc.go:9`. The F4 entry matches `watchForJoiner` as shown.

Further tool calls (1):
- I read the branch diff of `contracts/orchrole/role-landing-halts.md` and `internal/landingqueue/doc.go`, and grepped the docs, patterns, contracts and the landing packages for "each gate", "every gate", "gate mark" and "move mark". My context held neither file's changed text and none of the other sites that might restate the changed wording.

I created no throwaway repository.
