---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: ruling
    reason: "The parent ruled that PATTERN-test-isolation stays; card 4 drops its edit of the pattern and the server-starting part of its TestFarmPair step."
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
    disposition: ruling
    reason: "The parent added to D5 that an own-user runner serves no sender whose offer logs in as the farm user; the plan's shared decision and card 12 already say so, so no change was made."
  - id: F10
    disposition: fixed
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
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
---

# Fixer-report, plan round 1

Only plan files under `_lym/plan` changed. No test was added or changed, so nothing was red-checked.

## Changes

- F1, card 2 step 5: the drop-in holds `AllowStreamLocalForwarding no`, with the reason, and the setup test checks that line.
- F2 (ruling), card 4: no `PATTERN-test-isolation.md` edit, and the `TestFarmPair` step drives `lym gate farm start` through a recording `sshkit.ForcedCommand` stand-in.
  It checks the word `start` and a handoff naming the peer, the origin, the candidate and 3 slots, and starts no server.
  Card 7's `TestFarmPair` step now builds its own forced command over the real entry, which serves `port` and `forward` and starts no server.
- F3, card 2 step 3: root only pipes in the operator's `lym`.
  One `runuser -u` call as the farm user holds the lock, reads the pid, sends SIGTERM, saves the piped bytes, compares and renames.
  The bound is stated.
  Step 1 also refuses when `runuser` is missing.
- F4, card 2: `Approve` puts the dropped hubs' ports into the peer's `Revoked` entry with its own revision, through `withRevokedPorts`.
  The `RevokedPeer` comment covers a narrowed peer, and the first row of `TestPolicyFileFollowsEveryChange` gains a step.
- F5, card 3: `entryFailure` judges exit 2 ahead of the `lym farm:` line, with the input and the two ways past it.
  Card 2 names the opposite case beside its sentence on an older operator's `lym`.
- F6, card 7: `drainingWithForward`'s drain condition is narrowed, and `as today` is gone.
- F7, card 7: `greet` sends the loopback candidate only while the link's port is above 0.
- F8, cards 10 and 11: the key line carries `PATH=<path>` through a new `Dirs.Path` and `linkLine(lym, path, peer)`, and `TestPeerVerbs` expects it in the exact line.
  Card 10 says the listener reads its toolchain on that `PATH`.
- F10, F11, F12, F20, card 8: new Edit targets and the rules for the bar, the throttle, `unlinkedHubPeers`, the texts and `State.DownReason`.
  `internal/gatecli/doc.go` left the Uses of cards 1, 3, 4, 5, 6 and 7.
- F13, card 10: `pattern/PATTERN-cli-cobra.md` under Edit.
- F14, cards 7 and 12: `pattern/PATTERN-daemon-wakeups.md` under card 7's Edit and card 12's Extends, with their bullets.
- F15, F16, F17, F23, card 4: the release background, the gateslot texts and second search, the refusal text with its test under Uses, and the token check's new place.
  Card 1's `start` subtest reads the server's command line from `/proc`.
- F18, card 7: `awaitFarmForward` no longer calls `State.ForwardDestination`.
- F19, card 2, the overview and card 12: `MakeOffer` stores only a farm-user destination, and the texts say the hold applies while the record is not in own-user mode.
- F21, card 12: `open` reads `OwnUser.Senders` anew and ends the loop when the sender is gone.
- F22, card 11: the lock's path derivation, and `pattern/PATTERN-lym-files.md` under Extends.
- F24, card 1: `cmd/lym#TestFarmModeArgs` and its sentence dropped.

## Self-check

- fix-consistency, LOW, the overview's mid-plan sentence that every card's tests start farm servers directly: fixed, reworded.
- fix-consistency, LOW, an empty `Dirs.Path` in card 11: fixed, an empty `Path` omits the prefix.
- fix-consistency, LOW, card 4's `lymbin` Edit entries now orphaned: disputed, premise false.
  The affected-set lens's report shows `internal/testkit/lymbin/lymbin.go:2` is a hit of card 4's `installs and starts` search, so the entries stay justified.
- fix-claims: no findings.
- fix-proposal, MEDIUM, F3's lock cannot span separate `runuser` calls: fixed, one `runuser` call does every step and saves the piped bytes first.
- fix-proposal, LOW, a narrowed peer re-approved for a dropped hub takes a new port: fixed, the card says so.
- fix-proposal, LOW, `PATH` frozen into the key line at approve time: fixed, the card says approving again refreshes it.
- fix-proposal, LOW, the `/proc` read assumes a shared PID namespace: disputed, premise false.
  Card 4's earlier text gave the server `unshare --user --map-current-user --mount --keep-caps` as `lymbin.StartFarm`'s namespaces, with no PID namespace, and the fork found no PID namespace flag in `farm_linux.go`.
- fix-affected-set, LOW, the `pair.go` file header names the start script: fixed, card 4 says the header follows.

## Disputed

Nothing of the review's findings is disputed.
The two fork findings disputed above are recorded in the self-check.

## Deferred

Nothing deferred.

## Rulings

- F2: the parent ruled that `PATTERN-test-isolation` stays as it is.
  Card 4 drops its edit of that file and the part of the `TestFarmPair` step that starts a farm server, and card 1's test keeps the started server under `lymbin.StartFarm`.
  Carried out in full; the parent was not told, since nothing was left undone.
- F9: the parent ruled that an own-user runner serves no sender whose offer logs in as the farm user, with no second destination on the offer.
  The shared decision and card 12 already say so, so no change was needed; the parent was not told.
