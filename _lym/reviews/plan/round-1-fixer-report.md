---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposal read packages and origin from `d.liveHubs`, but `linkedHub` (`internal/peercli/link.go:26-43`) holds neither. Card 2 now adds `Origin` and `Packages` to `linkedHub` and `liveHubs`, and drops the forward reference to card 8's `ownOffer`."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Proposed `Declined []string` filled by `approvePending`. A string list cannot detect a changed package set, so card 5 gives `Peer` `Declined []DeclinedHub` (origin and packages), and `Approve` derives it from the shown offer and the approved hubs instead of taking it from `approvePending`. Removal on approval runs on every approval path."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Proposed that the side whose name sorts first keeps its older link. Each side judges age from its own two connections and can disagree, closing both. Card 10 keeps the connection that the machine whose name sorts first dialled, which both sides compute from the names alone."
  - id: F10
    disposition: fixed-differently
    reason: "Proposed an empty `PolicyFile`. `Dirs.appliedPath` (`lymnet/peerengine/dirs.go:70-72`) joins the directory of `PolicyFile`, so an empty one resolves into the working directory. Card 10 points `PolicyFile` at a path under the service's own state directory."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Fixer-report, plan round 1

## Changes

Only plan cards under `_lym/plan` changed.

- F1: card 4 adds `PendingOffer.Digest` (SHA-256 of the `Offer` field alone, so a re-exchange's new source and time do not change it). Card 5's `Approval` carries `PendingDigest` in place of `PendingKey`, `takePending` refuses a mismatch naming the verb again, and the test row and the sentence on replacement under another key are rewritten. Card 11 passes the shown offer's digest.
- F2: card 8's `needsApproval` is also true for a package missing from an accepted hub's `Packages`, with a test row. Card 11's routing text names it.
- F3: card 10 has each side, on an open link at each recheck and `Kick`, check approval, send a fresh offer and link frame, and ask `HeldRelease` again; "one push at a time"; a test row for a release stored after the link opened. Card 9 says `Kick` reaches open links this way and never by dialling.
- F4: card 2's `runOffer` fills `OfferRequest.Hubs`; `linkedHub` and `liveHubs` gain origin and packages; `TestPeerVerbs` rows for the token's hubs and for `approve --offer` recording the packages. Not checked with `lym loom validate-plan --overlay`.
- F5: card 2 adds `deps.sshdAnswers` with its wiring and the harness value, and the two `TestPeerVerbs` rows.
- F6: card 5 adds `Peer.Declined` and `DeclinedHub` with a test row; card 8's `needsApproval` treats a declined origin as answered until its packages change, with a test row; card 11 states the rule.
- F7: card 8's `exchange` ends the connection, recording nothing, when the offer's `Machine` differs from the hello name or names this machine, also on fresh offers over an open link; card 4's `dropMarkedPastCap` removes the lock file too, with a test assertion.
- F8: card 10 re-checks approval under the link's key at each recheck and `Kick`, with a `Revoke` test row.
- F9: card 10 states one link per peer name and the tie-break.
- F10: card 10's test flags also set `FarmUser` false, `WSL` false and a `PolicyFile` under the service's own state directory, and the bound names what they skip.
- F11: card 11's `approvePending` calls `SyncLinkLine` with `linkLineRefusal` handling and adds `farmUserNote`, with a test assertion on the relay key line.
- F12: card 5's `checkOffer` calls `checkPackages`; `approvedPackages` returns an error for a rejected name and `Start` refuses without writing a script; test row for `git;reboot`.
- F13: card 9 adds `testHost` to its Edit list and sets `HubFacts` there. No test was found that starts the peer-service mode through it; the card's wording stays valid either way.
- F14: card 2 adds `unlinkedWayForward` and `peerCause` to its Edit list with the new way forward, and the `TestPeerVerbs` list row's text. `peerCause` has no test of its own in `internal/gatecli`; whether a test asserts its text through a caller (`pair.go`, `farmssh.go`, `farmroute.go`) is unverified.
- F15: card 6 adds `internal/gatecli/farmdoc.go` and the widened search.
- F16: cards 1, 7, 8 and 10 name a test file per tier.

Gate repair after the report: card 1's `status_test.go` test line no longer carries the word `untagged`, which the tier check read as a second tier word beside `tier0`, and card 8's After list gains `4-pending-store`, the card its Intent names.

No code, test or test assertion was written, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM, `Declined` not under card 8's Uses and not in card 5's impact: fixed; card 5's impact now names the record's declined hubs. The Uses list is left, since `needsApproval` reads the record passed to it.
- fix-consistency, MEDIUM, fresh offers over an open link and the hello-name check: fixed in card 8.
- fix-consistency, MEDIUM, card 9's Bound line stale: fixed.
- fix-consistency, LOW, row for `Revoke` reaching the service: not changed, a plan row.
- fix-consistency, LOW, card 2 forward reference to card 8: fixed by dropping it.
- fix-consistency, LOW, `Digest` missing from card 11's Uses: fixed.
- fix-consistency, LOW, declined-with-changed-packages row: fixed in card 8.
- fix-consistency, LOW, card 2 versus card 5 trust row: no change, pre-existing split that card 5 resolves.
- fix-claims, MEDIUM, `linkedHub` holds no origin or packages: fixed.
- fix-claims, MEDIUM, empty `PolicyFile`: fixed.
- fix-claims, LOW, lock file claim and `Declined` claims: hold, no change.
- fix-proposal, MEDIUM, tie-break by age: fixed differently.
- fix-proposal, MEDIUM, fresh frames unbounded: fixed with one frame per trigger and a one-second floor.
- fix-proposal, MEDIUM, digest over source and time: fixed.
- fix-proposal, LOW, `Declined` removal on every path: fixed.
- fix-proposal, LOW, declined-packages row: fixed.
- fix-proposal, LOW, forward reference: fixed.
- fix-affected-set, LOW, `gatecli` test on `peerCause`: read `peerCause`'s callers; no direct test, assertions through callers unverified; the card's way forward text change is noted.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
