---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The review offered two changes, adding the rest of the message or ending the quote with an ellipsis plus a paraphrase line; the ellipsis form was made, with the way forward marked as `way forward: …` inside the block. The printed text of the way forward was not read from a pane, so only a paraphrase after the block is given."
  - id: F3
    disposition: fixed
---

## Changes

F1 is a `decision`-class finding held by the parent and is left out.

- `docs/research/trial-step3-rerun-cs-sbone.md`, F2: the quoted refusal now ends `way forward: …`.
  A paraphrase line after the block says the way forward tells the operator to copy the shipped policy file to the hub's grants file and approve it again, as `OutdatedAgentPolicyWayForward` (internal/tenting/tenting.go:679-685) builds it.
- Same file, F3: the two named mid-phrase wraps are rejoined at clause breaks.
  The self-check found the first join over 120 characters and a third wrap in the same shape, so the opening sentence and the write-probe sentence are also broken at clause boundaries.
- Commits: `9f8dd0135` and `5ac272c42`.
  The guard gate passed (tier0 and tier1 guard runs, no failures), and `lym loom lint-comments` reported ok.
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness, LOW: paraphrase looser than the code about the repository commit; left as is, since the note's point holds.
- fix-code-correctness, LOW: quoted text is the format string's expansion and unverified against pane output; fixed differently, by marking the cut and giving the way forward as a paraphrase only.
- fix-code-correctness, NIT: paraphrase line over 120 characters; fixed, as two sentences.
- fix-code-consistency, LOW: joined line 12 over 120 characters; fixed, broken before `on`.
- fix-code-consistency, LOW: paraphrase line over 120 characters; fixed, same change as above.
- fix-code-consistency, LOW: mid-phrase wrap in the write-probe sentence; fixed, broken after `identity`.
- fix-proposal, LOW: paraphrase line over the limit; fixed, same change.
- fix-proposal, LOW: "copy the shipped policy over the approved one" names the wrong target; fixed, now "to the hub's grants file".

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
