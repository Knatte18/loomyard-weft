---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report, round 1

All findings are fixed and committed, none disputed or deferred.
The guards gate and the tier1 tests of the changed packages passed.
No test covers the behavior of F1, F2 or F5 to F7, and I did not reproduce those by running.

## Changes

- F1: `openRelayed` runs at most one try per far machine.
  It reads the running tries before it reads the links, so a try that ends in between is not doubled.
- F2: at most four heard announcements per source address, and a full table drops the one heard longest ago.
  `loginsTo` tries the addresses chosen longest ago first.
  `docs/gate-farm.md` says what a forger can still do.
- F3: the discovery rule, the WSL bound and `docs/gate-farm.md` limit learning by dialling to the tailnet.
  The unverified index line in `PATTERN.md` already names a linked relay and does not repeat the old Rule, so it is unchanged.
- F4: `lymnet/farmwire/doc.go` describes the relay frames and relayed connections.
- F5: a peer holds at most `maxRelayedPerPeer` relayed connections through a relay.
- F6: the refusal warning is keyed by the asking peer and cleared when a connection of it opens.
- F7: a kick during a round of SSH sessions makes the round run once more.
- F8: `lym peer list` lists a machine that claims a linked peer's name under another host key, or one of several that claim it.
  `TestPeerVerbs` checked red: with every claimant of a linked name hidden, the list case failed on `list found`.
- F9: the guide and the package doc name the refused host key that does not show.
- F10: the guide says which runs a restarting service waits for.
- F11: `pattern/PATTERN-lym-files.md` lists the record of machines heard.
- F12: the refusals, the template comment and `docs/overview.md` name the join by name and the relay.
  I also changed `blockedRefusal` in `lymnet/farmserve/peers.go`, which offered `--ssh` alone.
  The unverified template comparison: the tier1 tests of `internal/gateslot` passed with the new comment.
- F13: the wire tables cover the relay messages and frame numbers.
  `TestDecodePairing` checked red: `FieldNames` failed with the `from_relay` tag renamed,
  and `FrameTypeValues` failed with `FramePeerRelayData` renumbered.

## Self-check

- fix-code-correctness, LOW, a request from a relay ended the asking peer's warning episode: fixed as proposed.
- fix-code-consistency, LOW, the doc comment of `Run` still said a caller behind a port proxy is never learned by its own connection: fixed as proposed.
- fix-proposal, LOW, the list told the operator to join a machine under a linked peer's name: fixed as proposed by the finding's evidence;
  the line now says to join it only when that peer's SSH host key has changed.
- fix-proposal, LOW, a flood from many addresses wrote the record and woke the loop on every packet: fixed with my own change.
  An announcement that displaces another in a full table is recorded and tried at the next read alone.
- fix-proposal, LOW, the guide's sentence on hiding a machine left out forging from the machine's own address: fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
