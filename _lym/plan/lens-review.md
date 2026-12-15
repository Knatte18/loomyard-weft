# Lens review — Plan-Write

Every lens fork returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.
Duplicates across lenses are merged into the first line naming them.

- guard-reach 2 / way-forward 1 / coverage 1 — BLOCKING — fixed differently: proposed watching the policy file or dropping the sender's early stop; not made, since a file watch adds an inotify dependency and dropping the stop sends leases to a refusing server. Card 7 instead rereads the policy on a bounded `PolicyRecheck` in `dialer.serveRuns`'s report loop and sends a report when the refusal or reported slots change, with a `-test-policy-recheck` flag; the overview gains a Shared Decision.
- guard-reach 1 — BLOCKING — fixed as proposed: card 9 adds a read-only `lym-state-peers` grant in `internal/tenting/agentpolicy/grants.yaml` for the record's directory and its lock, keeping `lym-credentials` unread; the overview names it.
- forced-edits 1 / guard-reach 4 — BLOCKING — fixed differently: proposed keying `dialer.hub` by `<peer>--<hub>`; not made, since `--` can appear in plain names (guard-reach 4). Card 7 keys pairings as `<peer>/<hub>` with a directory per peer, lists `internal/farmserve#dialer`, `#newDialer` and `#pairingsDir`, names the scheduler caller `<key>#<n>` and nests the tree and build stores by the key; the overview's pairing-identity decision follows.
- forced-edits 2 / row-validity 1 — BLOCKING — fixed as proposed: card 9 lists `pairedFarmDestination`, `joinFarmInBackground`, `farmcore#JoinFacts` and `#JoinDue`, takes the chosen peer's destination ahead of `pairedFarmDestination`, adds `gate.farm.peers` to its way forward, and rewrites every later `TestWriteFarmMachineSetup` step.
- coverage 2 / way-forward 3 / way-forward 11 / way-forward 12 — MEDIUM — fixed differently: proposed either an `Added after Discussion` entry or starting the chosen peer at its D1 destination; took the second. Card 6 drops `PeerNotPaired`, chooses the first approved candidate at a farm-user destination and bars `PeerUnreachable` when none is; card 9's `choosePeerFarm` gives every farm path the chosen destination, and `PeerNoneApproved`'s cause names the hub's peers when `gate.farm.ssh` is empty; the overview's "Reach in this part" is rewritten.
- guard-reach 3 — MEDIUM — fixed as proposed: card 7's `connection.answerLease` admits a grant again and releases and refuses one the policy no longer admits.
- coverage 3 — MEDIUM — fixed as proposed: card 10 adds a step holding the peer's one slot with the blocking fixture and checking a second call stays here for the cap, apart from the serving-off step.
- coverage 4 — MEDIUM — fixed as proposed: card 3's `list` also names a `gate.farm.ssh` no approved entry matches, with the way forward.
- coverage 5 — MEDIUM — fixed as proposed: card 3's `offer` on a farm-user machine refuses a `--ssh` of another user than the farm user, with a `TestPeerVerbs` row.
- row-validity 2 / coverage 11 — MEDIUM — fixed as proposed: card 7 replaces `PolicyFlags` with `farmkit#PolicyFile` and `#WritePolicy`, and card 10 rewrites the policy in place and lists `farmRig.reconnect` and `killServer` for its restart step.
- row-validity 3 — MEDIUM — fixed as proposed: card 7 says `TestRun`'s stored-pairing paths move to `<pairings>/peer/hub.json`, every other check holding.
- row-validity 4 — MEDIUM — fixed differently: proposed adding a log capture to `TestRun`; not made, since card 10 already reads the server's stderr through the rig. `TestRun`'s row now asserts the drop and the served pairing only, and card 10 asserts the log line.
- row-validity 5 — MEDIUM — fixed differently: proposed nothing concrete beyond the seam gap; card 3 adds a `hubFarm` seam to `deps`, and `TestPeerVerbs` stubs it instead of building a hub fixture.
- row-validity 6 / forced-edits 9 — MEDIUM — fixed differently: proposed release-kit helpers; not made, since a record written through `state.WriteJSON` needs no release key. Card 9 adds `writeSenderRecord`, `peerengine#Dirs.RecordPath` (card 1), a state home per `newFarmRig`, the entry appended after `callEnv`'s in `farmRig.gate` and `farmRig.pair`, and `newDotnetFarmRig`'s calls through `farmRig.gate`.
- forced-edits 3 — MEDIUM — disputed, premise false: `pickFarmMachine` (`internal/gatecli/farmthrottle.go:108-115`) already refuses an unnamed pick among several machines naming them, `FarmBarLine` passes the list to `throttleOf`, and the `farmThrottleSetCmd` help text speaks of a hub "paired with one", still true of such a hub.
- forced-edits 5 — MEDIUM — fixed as proposed for `internal/gatecli/farmdoc.go`, `docs/overview.md` and the rest of `docs/gate-farm.md` (card 9), and the package tree in `docs/overview.md` (card 3); disputed, premise false, for `internal/gateslot/doc.go:83`, which says a farm throttle is one machine's record, and `internal/hubview/templates/farm.html`, whose "No farm machine is paired" stays true.
- forced-edits 6 — MEDIUM — fixed differently: proposed extending `TestFarmRunRoute`'s allowed list if peerengine imports farmwire; card 1 states peerengine imports no `farmwire`, so the list needs no change.
- way-forward 2 — MEDIUM — fixed as proposed: card 7's unaccepted-origin refusal names every accepted origin plus the new one and the peer's current `--slots`.
- way-forward 4 — MEDIUM — fixed as proposed: card 9 refuses the start on a prime with no origin remote, naming `git -C <prime> remote add origin <url>`.
- way-forward 5 — MEDIUM — fixed as proposed: card 1's port-range refusal names the peer setup script's rerun on a farm-user machine.
- way-forward 6 — MEDIUM — fixed as proposed: card 1 writes the whole policy from the record whenever the directory exists, and the way forward names the script, then the same verb again; `TestPolicyFileFollowsEveryChange` checks the rerun.
- coverage 6 — LOW — fixed as proposed: `TestPolicyFileFollowsEveryChange` reads the record's path through `ReadPolicy`.
- coverage 7 — LOW — fixed as proposed: `TestPeerVerbs` also refuses `serve on` under a strand and in a tent.
- coverage 8 — LOW — fixed as proposed: card 10 turns serving on again and checks the next run reaches the farm.
- coverage 9 — LOW — fixed as proposed: `TestRun` gains a row refusing a pairing whose peer is `..`.
- coverage 10 — LOW — disputed, every fix worse: a kept-off field now would have no writer or reader in this part, dead code `PATTERN-test-only-code` forbids; peer-placement-keep-off adds it, and `PATTERN-tolerant-records` keeps older files readable.
- way-forward 7 — LOW — fixed as proposed: card 7's unapproved-peer refusal names `lym peer offer` on the peer and `--offer`.
- way-forward 8 — LOW — fixed as proposed: card 1's release-key refusal names `lym machine release trust` and a fresh offer.
- way-forward 9 — LOW — fixed as proposed: card 1's machine-mismatch refusal names its way forward.
- way-forward 10 — LOW — fixed as proposed: card 3 names `--slots 1` or more, and refuses a revoke of an unknown machine naming `lym peer list`.
- forced-edits 4 — LOW — disputed, premise false: `connection_test.go:110` calls `sched.request` directly, inside `TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied`, which card 7 lists, so no hand-built connection meets the admission.
- forced-edits 7 — LOW — fixed as proposed: card 3 extends `pattern/PATTERN-cli-cobra.md`'s Package naming list with `peercli`.
- forced-edits 8 — LOW — fixed as proposed: card 6 places `BarNoPeer` inside `Bar`'s iota block.
- row-validity 7 — LOW — fixed differently: proposed a tier0 row for the mirror; card 10 asserts `RefusedSince` holds across two calls under one refusal, which a reset on every report fails.
- row-validity 8 — LOW — fixed as proposed: card 5's row keeps only the peer-and-origin half.
- row-validity 9 — LOW — fixed as proposed: card 7 creates `answerLog.askAs`.
- row-validity 10 — LOW — fixed as proposed: card 9 adds `TestFarmBar`'s `peer` column.
- row-validity 11 — LOW — fixed as proposed: card 10 states why it is a top-level test on a rig of its own.
