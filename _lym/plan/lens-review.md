# Lens review

Every lens fork returned a report: coverage, row-validity, forced-edits, guard-reach and way-forward.
Numbers are the report's own order.
A finding two lenses share is fixed once and has a line under each.

## coverage

- 1, MEDIUM, no test drives the sender's `start` — fixed as proposed: `sshkit.ForcedCommand` moves to card 4, and a step of `TestFarmPair` runs `lym gate farm start` against the real `lym farm entry`.
- 2, MEDIUM, the pinned candidate has no test — fixed as proposed: card 7's holding row of `TestRunKeepsItsForwardSession` reads the candidates frame.
- 3, MEDIUM, no test has two forwards — fixed as proposed: card 7 adds a subtest of two peers' forwards read through `State.For`.
- 4, MEDIUM, no test names the refresh of the hub list — fixed as proposed: card 12 starts the runner before a hub names it, and adds `Options.HubsRecheck` with a test flag.
- 5, LOW, `askFarmPort` has no test — fixed as proposed: card 7 adds an SSH transport step to `TestFarmPair` over the real entry.
- 6, LOW, `ownUserOfferNote` has no test — fixed as proposed: card 11's `TestPeerVerbs` subtest reads the note.
- 7, LOW, the runner's down cause is a log line the card does not name as such — fixed as proposed: card 12 says the log line is that cause. No test reads `linkFailure`'s wording, since a wrong wording lands, loses or corrupts nothing.
- 8, LOW, the remote address check has no test — fixed as proposed: card 9's subtest dials a non-loopback name that connects to a loopback listener.

## row-validity

- 1, MEDIUM, card 1's rows cannot read stdout — fixed as proposed: `lymbin.RunWithEnvSplit` for the words without stdin, and a redirecting shell for `start`.
- 2, MEDIUM, card 2's revision step cannot tell its two sides apart — fixed as proposed: the revision rises at every locked change on a farm-user machine, with or without a script.
- 3, MEDIUM, card 2's notes never hold the script path — fixed as proposed: neve runs `offer septim --ssh` first.
- 4, MEDIUM, the SSH candidate loses its only test — fixed as proposed, with coverage 2.
- 5, MEDIUM, no test reaches a successful `start` — fixed as proposed, with coverage 1.
- 6, MEDIUM, card 12's revoke step could edit the developer's `authorized_keys` — fixed as proposed: card 11 takes the path from `os.UserHomeDir`, and card 12 sets `HOME` on every call of the sender's side.
- 7, LOW, card 10 names no seam for the environment — fixed as proposed: `deps` gains `sshSession`.
- 8, LOW, card 6's lease needs a short path and a named peer — fixed as proposed.
- 9, LOW, a `heldFarm` with no link has no stated meaning — fixed as proposed: it records nothing.

## forced-edits

- 1, MEDIUM, card 4 falsifies `PATTERN-lym-release`'s background — fixed as proposed.
- 2, MEDIUM, ways forward that promise this hub's build — fixed as proposed, on card 4, which removes the fetch, so card 6 finds them corrected.
- 3, MEDIUM, card 4 misses texts on the start script — fixed as proposed: the members and files join card 4, whose Intent names the search.
- 4, MEDIUM, `State.ForwardDestination` is left with no caller — fixed as proposed: card 8 deletes it.
- 5, LOW, card 1 lists `internal/farmserve/doc.go` under `Extends` — fixed as proposed.
- 6, LOW, help texts go stale — fixed as proposed: `statusCmd` on card 6, the other three on card 8.
- 7, LOW, comments outside card 8's targets go false — fixed as proposed.
- 8, LOW, a dead fixture in `internal/viewcli` — fixed as proposed, on card 5.
- 9, LOW, card 5 is silent on `writeFarmMachineRecord` — fixed as proposed.
- 10, LOW, the way forward of a server run as root is incomplete — fixed as proposed, on card 5.

## guard-reach

- 1, BLOCKING, a given-up forward may never be tried again — fixed as proposed: card 7 goes on trying at the ceiling wait, and the mark only drains a listener that holds no farm.
- 2, MEDIUM, the relay has no guard for an unpaired hub — fixed as proposed: card 10's `RelayFarmLink` refuses it, naming `lym gate farm pair`.
- 3, MEDIUM, a sender with a farm user cannot be reached by an own-user runner — fixed as proposed, the report naming no change: card 12 passes over such a sender with a true cause, and the overview records the limit. Letting `lym peer offer` name another user there would change a decided rule of an earlier part, which this record does not license.
- 4, MEDIUM, an own-user peer matched by `gate.farm.ssh` alone is chosen and then refused — fixed as proposed: card 8 does not count it as live, with a row.
- 5, MEDIUM, the repin mark is cleared by any farm — fixed as proposed, the report naming no change: card 6 ties the mark to the first peer's farm, the one `--repin` starts, in `repinHeld` and `hub.repin` alike.
- 6, MEDIUM, card 2's freed-port step is unreachable — fixed as proposed, with row-validity 2 and 3.
- 7, LOW, an older `Revoked` entry reads 0 — fixed as proposed: a missing applied file frees nothing.
- 8, LOW, exit 127's reason is false — fixed as proposed: card 3 drops that case for any exit with no `lym farm:` line.
- 9, LOW, two tent guards in `runFarmStart` become unreachable — fixed as proposed: card 4 removes them.
- 10, LOW, the own-user refusal in `startFarmOverSSH` cannot occur — fixed as proposed: card 8 drops it and states the order in `runFarmStart`.
- 11, LOW, the missing farm user refusal is barely reachable — fixed as proposed, the report naming no change: card 2 names its input, a script copied to another distribution or a user removed since.

## way-forward

- 1, BLOCKING, a given-up forward cannot be brought back — fixed as proposed, with guard-reach 1.
- 2, MEDIUM, the fresh approval drops the peer's hubs — fixed as proposed: cards 11 and 12 say to repeat `--hubs` and `--slots`.
- 3, MEDIUM, the offer named to a farm-user sender is refused — fixed as proposed, with guard-reach 3.
- 4, MEDIUM, an unpaired hub has no reachable next step — fixed as proposed, with guard-reach 2.
- 5, MEDIUM, messages still promise that a start installs the hub's build — fixed as proposed, with forced-edits 2.
- 6, MEDIUM, a broken installed `lym` prints no way forward — fixed as proposed, on card 3.
- 7, MEDIUM, rerunning the script cannot free a taken port — fixed as proposed: card 7's cause also names ending the process that holds the port.
- 8, LOW, the repin mark with several farms — fixed as proposed, with guard-reach 5. `report`'s cause for another pin stays, since the second step it names works for an own-user farm.
- 9, LOW, a held server lock names no next step — fixed as proposed, on card 2.
- 10, LOW, half of the step for a sender with no destination is missing — fixed as proposed, on card 12.
- 11, LOW, the `gate.farm.peers` set can drop other peers — fixed as proposed, on card 10.
- 12, LOW, exit 127's stated input is wrong — fixed as proposed, with guard-reach 8.
