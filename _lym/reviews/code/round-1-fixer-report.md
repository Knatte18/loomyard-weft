---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "the new way forward covers a text inject only; a command inject into the hub's orch keeps the relaunch wording, since a command has no form as mail and the proposed post would not carry it"
  - id: F4
    disposition: fixed
---

## Changes

Commit `29ecf0c73` (F1 and F3, which share `pattern/PATTERN-agent-addressing.md`):

- F1: the Rule line of `## Tented to untented` now states the exception for a post, reply or forward to an orch of the sender's own hub.
- F3: a refused text inject into an orch of the hub now names `lym creel post <orch> "<text>"` as the way forward.
  The choice sits in `refuseTentedInject` in `internal/creelengine/tenting.go`, since `verbs.go` is at its file-length ratchet.
  The orch test is shared with `refuseTentedMail` as `takesTentedMail`.
- F3: the "In one hub" bullet of the pattern background and the tented-senders section of `internal/creelengine/doc.go` state the new way forward.
- F3: `TestStore_TentedSenderMail` rows now carry the expected refusal text each.
- Red check: with the post way-forward branch disabled, `TestStore_TentedSenderMail/GuardsTheGoal_ATentedOrchsInjectIntoItsHubsUntentedOrchIsRefused` ran and failed, its error still naming `relaunch ly:orch under tenter`.

Commit `d1e746579`:

- F4: the `PATTERN-tent-exits` entry in `PATTERN.md` reads "daily budget" again.
  "Reaching outside from a tent" became "Reaching out of a tent" to stay within the rule text cap.

Commit `870b8102e` (self-check finding on F1):

- `docs/overview.md` states that a post, reply or forward to an orch of the sender's own hub passes, beside the daemon's tented refusal.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, `docs/overview.md` states the tented rule with no exception: fixed as proposed.
- fix-proposal, LOW, the same sentence of `docs/overview.md`: fixed, merged with the finding above.

## Disputed

## Deferred

## Rulings
