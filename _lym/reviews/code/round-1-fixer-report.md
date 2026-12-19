---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The declined-hub package fallback reaches the approval text only for a change with no offer, not for every approval as proposed. Approve's offer branch records no declined packages, so passing the declined list there would show packages the yes does not record."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "No `lym peer` verb in this build leaves an approved peer with declined hubs only, but the state is not unreachable: peerengine.Approve accepts an empty hub set, and the approve verb before 57cbf65b5 could record a peer with no hub. The row is kept and builds the state through peerengine.Approve, and doc.go needs no statement that the refusal is unreachable."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1, commit d9365fa13: `pattern/PATTERN-cli-cobra.md` lists `versioncli` as a deviation.
- F2–F6, commit d9eff65ef:
  - F2: `peerengine.Approve` gives a declined hub admitted by a change its declined packages; `hubPackages` shows them (fixed differently).
  - F3: the change-path subtest re-approves over `gate.slots` 6 and 3 with no retired count.
  - F4: the same subtest refuses a re-approve that admits no hub, with the record unchanged (fixed differently).
  - F5: a failed capacity read refuses only without `--slots`, and `default_slots` is left out when it is unknown. A new assertion covers it.
  - F6: `subjectOf` refuses another machine's token before any question; the refusal table has a row for it.
- F7, commit 2b874282e: the approve help names the hardware-thread source.
- F8, commit 81c2bfae7: the retired `farm.slots` warning offers a count only when the file holds one. No test added.
- Self-check follow-up to F5, commit 5a21281f3: `docs/gate-farm.md`, `runApprove`'s comment and the approve help say the capacity appears only when it can be read.

Each commit group passed `lym gate test --guards` before it was committed.

### Red checks

All in `TestPeerVerbs` (`internal/peercli`, tier0), each break restored afterwards:

- F2, engine and text fallbacks removed: the change-path subtest failed on the re-approved peer's empty packages and on the confirm text.
- F3, `gate.slots` branch disabled: it failed on the third slot question.
- F4, empty-answer refusal removed (run alone, since the F5 break hid it): the re-approve exited 0 and the record changed.
- F5, refusal restored for `--slots`: `approve --slots` with unreadable hubs exited 1.
- F6, machine check disabled: `ATokenOfAnotherMachine` asked one question, want 0.

## Disputed

## Deferred

## Handed to the parent

## Rulings

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (`default_slots` omission not stated in `docs/gate-farm.md`, the approve help and `runApprove`'s comment): fixed.
- fix-proposal, LOW (the same omission in `docs/gate-farm.md`): fixed, merged with the finding above.

Two forks noted, as outside this change: an approval from an offer whose `--hubs` names a previously declined hub the offer does not list records it with no packages and drops the declined entry.
The confirm text shows `none` for it, which matches the record.
