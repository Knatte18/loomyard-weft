---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed change dropped the post-time comparison altogether. That also answers a new message reusing a sending id, with the same receiver, reply-to id and body, with the old id, so it is lost while its sender is told it was delivered. The post time is instead a clash only when it is more than twice the outbound deadline (two hours) from the held one, which keeps the two carriers' copies one message."
---

## Changes

- F1 (`17ad48e7d`): "two interfaces" reads "interfaces" in the Rule line of `pattern/PATTERN-network-module.md` and in its `PATTERN.md` entry.
- F2 (`99c56beca`, then `f1f713371`), `internal/creelengine`:
  - `DeliverMachine` no longer refuses a repeat for a post time within `repeatPostTimeBound` of the held one.
    Its doc comment, its clash refusal and the package doc say so.
  - `TestStore_MachineInbound`: the row `AMessageThePeerProgramDeliveredIsStoredOnceWhenTheRelayBringsItToo` delivers the relay's copy one minute later.
    With the old comparison restored it failed with the id-clash refusal.
  - The row for a clash in one field did pin a clash on post time alone (one second), which answers the review's unverified fact.
    Its mutation is now three hours, under the name `FarPostTime`.
    With the bound raised a hundredfold it failed with `FarPostTime: DeliverMachine = <nil>`.
  - `99c56beca` carries the `Loosened-Check` trailer for the narrowed assertion.
- `_lym/landing/summary.md`: corrected the sentence saying the stand-in's take and settle is held by review alone, removed the line saying no test has been run, and added a hand check for bodies the relay may rewrite.
  `lym loom validate-description` passes.

The last `lym gate test --guards ./internal/creelengine` passed on the tree of `f1f713371` but for a later rewrap of one doc comment sentence, which the comment lint asked for.

## Self-check

All lenses returned a report.

- fix-code-correctness, LOW, the two carriers may hand creel different bodies: deferred (merged with the next line).
- fix-proposal, MEDIUM, the two carriers may hand creel different bodies: deferred.
- fix-proposal, LOW, a reused sending id with identical text is answered with the old id: fixed with my own change, the two-hour bound (`f1f713371`).
- fix-code-consistency: no findings.

## Disputed

## Deferred

- Self-check finding, bodies that differ by carrier.
  - reason: the relay reads its copy through `inboundText` (`internal/slackengine/inbound.go`), which reduces `<url|label>` to the URL, while a link hands creel the body as posted.
    If Slack turns a bare domain or a mail address in a posted message into such a link, the two bodies differ and the second copy is still refused as an id clash.
    Whether Slack does this is unverified: no test or code in the repository shows what it returns for such text.
    What closes it: send such a text over the relay between two machines and compare what arrives;
    if it is rewritten, the bridge reader must restore the link's label for bridge messages.

## Handed to the parent

## Rulings
