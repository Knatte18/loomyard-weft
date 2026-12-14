# Give review and fix agents rulings recorded after a finding was raised

A call that marked a review finding in scope could be narrowed moments later by a ruling recorded with
`lym loom decision rule`, and nothing told the next review round or the fixer.
The review could then ask for a build the ruling rejects.
Rulings now reach both.

- `lym loom decision rule` sends the run's live agents a notice quoting the whole ruling,
  and its output reports who got it, who was held back and which posts failed.
  The parent directive admits that notice as the parent's instruction.
- A review round after the first lists the rulings recorded since the previous round started.
  A ruling that bears on a finding narrows what is left to build for it, including a finding ruled in scope.
- The fix step may follow a ruling that narrows a finding that is not `decision`-class.
  It marks the finding `fixed-differently`, or `deferred` when nothing is left to change, with the ruling as the reason.

Closes #453

## Design decisions

- The earlier in-scope call is not rewritten or marked in the record.
  The review is given the later rulings and decides which bear on which finding.
- "Recorded since" is judged by digest: each round's snapshot stores a digest of every ruling block present at its start
  (`ruling_digests`), so a ruling rewritten with new text counts as new.
  "New" means absent from the previous round's digests.
  A ruling already present at that round's start is not listed again,
  so later rounds depend on the quote the review writes into the carried finding.
  The exception is a previous snapshot with no digests, written before this change or after a failed ruling read:
  the next round then lists every ruling in the record, older ones included.
- The listed rulings are not ordered against an in-scope call.
  A ruling recorded since the previous round started, but before a later in-scope call on the same finding,
  is still presented as narrowing that call.
- A finding held by the parent and not ruled in scope keeps the held rule in review, whatever the rulings say.
- A ruling's premise is not checked when it is recorded.
  The review is instead told to check it against the code,
  and when the premise is false to carry everything the finding still asks for.
- `decision rule` now refuses a `--call` too long to fit in one notice, and writes nothing.

## To check by hand

- A review can resolve a finding on a ruling whose premise is false:
  the premise check is only prose in the review prompt (`priorFindingsBlock` in `internal/burlerengine/prompt.go`)
  and in `contracts/stencils/burler/burler-step-review.md`, and nothing enforces it.
- Check that the in-scope rule in `burler-step-review.md` and the per-finding line `narrowedByRulingMark`
  in `prompt.go` do not contradict each other.
  The stencil rule makes an exception for a false premise; the per-finding line does not mention it.
- Check the "wins over an earlier call" wording on `RoundContext.Rulings` (`internal/burlerengine/roundcheck.go`)
  against a finding that is held and not ruled in scope, which the review prompt keeps held despite any ruling.
- The tests look for parts of the new prompt text, not for how an agent acts on it or on the new stencil rules.

## Merge danger

**Door:** two-way
**Blast radius:** loom
