---
dispositions:
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

F8 and F9 share `pattern/PATTERN-peer-join.md`, so they landed as one commit, with a follow-up commit for a line the self-check found too long.

- F8, `lymnet/peerservice/doc.go` under `# Link`: after "at most one per peer name." the comment now says a link and a release push go to whoever claims an approved peer's name and public key.
  It adds that off WSL only the operator's own untagged tailnet machines reach that, and that a received release still installs only once `lymrelease.Install` verified it against the trusted key, newer and probed.
- F8, `pattern/PATTERN-peer-join.md` under `### The WSL bound`, before "Held by review alone.": two sentences say a link and a release push go to whoever claims an approved peer's name and public key, that in WSL that is the reach the bound already concedes, and that a received release still installs only once verified.
- F9, `pattern/PATTERN-peer-join.md` under `## Discovery`, after the bullet on `tailscale status --json`: one bullet saying the test-only flags of the `lym farm peer-service` mode bind and dial loopback addresses alone.
- No code or test changed, so no test was red-checked.
- `lym gate test --guards ./lymnet/peerservice` passed on the first edit.
  `lym loom lint-comments` first flagged a break in the new `doc.go` comment, which I reworded; it then passed.
  The reword and the follow-up split changed comment and markdown text only, and the gate was not run again after them.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, a line of the WSL bound sentence in `pattern/PATTERN-peer-join.md` ran past 120 characters; fixed as proposed by splitting it into two sentences.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached me this round.
The review's F10 is a `decision`-class finding held by the parent, so it is left out of this report.
