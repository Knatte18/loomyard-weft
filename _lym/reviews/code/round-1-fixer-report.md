---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The seam the review left unverified exists: creelfake.Delivery.SetStrands with PanePID set to the test process lets the in-process daemon take the test's strand claim as the orch's. The post goes to alpha::<shortname>:orch, not beta, since the daemon runs as machine beta and refuses a post to its own machine. The stand-in's Outbound is compared by holding the carrier's own letters, so the equality check is circular; the other-machine filter and both settle rows bind it."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The credit of the three rates is one method, heldLink.creditBlocked in lymnet/peerservice/link.go, which the release case, takeLetter and takeAnswer all call, in place of three credit lines at each of three sites."
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The sentence reads 'Between sides whose PeerLink sets Mail, it also carries FramePeerMail letters and FramePeerMailAck answers.' so that it fits the comment-lint line rules; the proposed sentence ran past the line limit."
  - id: F10
    disposition: fixed-differently
    reason: "The settle-delivered doc line is two sentences and the link.go header is two sentences, so that they fit the comment-lint line rules; the proposed text ran past the line limit or broke mid-sentence."
  - id: F11
    disposition: fixed
---

F1 and F6 are `decision`-class findings held by the parent, so this report leaves them out.

## Changes

Commits, oldest first:

- `creel peer mail: fix F2, F3, F4, F5, F7, F8, F10` holds the changes below, since the findings share files.
- `farmwire: fix F9` holds the `lymnet/farmwire/doc.go` sentence.
- `creelengine: fix fork finding on F7` holds one sentence in `internal/creelengine/doc.go`, from a self-check finding.
- F11 edits `_lym/landing/summary.md`, which is never committed; `lym loom validate-description` answers `ok`.

Per finding:

- **F2.** `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` in `cmd/lym/machinemail_integration_test.go` now runs its daemon on a delivery whose scripted orch strand has the test process as its pane.
  It posts two machine messages from the orch to `alpha::<shortname>:orch` through `creelcli.NewStrandClient`.
  It compares the carrier's `Outbound` with the stand-in's after `Hold` of the same letters, holds both to an empty result for another machine, and settles one letter with an empty refusal and one with a refusal on both sides.
  It asserts that neither side hands out a letter afterwards.
  `startMachineMailDaemon` takes the delivery as a parameter.
  The sentence "Its take and settle of outbound letters is held by review alone." is gone from `pattern/PATTERN-test-stand-ins.md`, and "for which letters it takes and refuses" is gone there and in `pattern/PATTERN-network-module.md`.
- **F3.** `PeerMail.Deliver` answers a refusal only for `hubregistry.ErrSharedShortname`, and an error for every other failed lookup, so the link offers the letter again.
  The `ToAnOrchOfAShortnameNoHubHolds` row now expects an error from both sides.
  `netkit.StandInMachineMail.Deliver` answers an error for a `To` whose shortname no entry of `Orchs` shares, and a refusal for another name of a shared shortname.
  The letter of the peer service's integration test that expected a refusal for an unknown shortname goes to `be:driver`.
  The peer-refused branch of `machineHoldWayForward` drops its claim about the route.
- **F4.** `takeLetter` and `takeAnswer` take `began := time.Now()` before the host call and call `open.creditBlocked(time.Since(began))` after it, on every outcome.
  Both doc comments say a slow host delays the reader.
- **F5.** `PeerMail.Settle` returns the daemon's error and its doc line about a daemon that no longer holds the letter is gone.
- **F7.** `SettleMachineDelivered` returns nil for a message returned with a reason `MachinePeerRefused` leads.
  The fold already keeps the return reason on `machineOutboundEntry.Reason` (`internal/creelengine/fold.go:420-423`).
  A new row of `TestStore_MachineOutbound` returns a message as the peer program and settles it delivered as the relay, and asserts it stays returned with the return notice alone.
- **F8.** `link()` sets `meeting.Mail` from the held link's latest `PeerLink` in the branch where no link opens.
- **F9.** The `# Peer exchange` section of `lymnet/farmwire/doc.go` names the mail frames.
- **F10.** The `GoClient` machine verb docs, the `MachineOutbound` doc and the `link.go` header name the carriers.
- **F11.** The blast radius line reads `machines`.

Red-checks, each run through `lym gate test` with the code broken and restored with `git diff` empty afterwards:

- `TestMachineMail_TheStandInAnswersAsTheCarrierDoes`, tier1, with `PeerMail.Settle` doing nothing and the lookup error of `Deliver` answered as a refusal.
  It failed on the `ToAnOrchOfAShortnameNoHubHolds` row and on the carrier's `Outbound` still handing out both letters after both settles.
- `TestStore_MachineOutbound`, tier0, with the F7 guard removed.
  The new row failed on its event list and on its notice count.
- The changed letter in `lymnet/peerservice/meeting_integration_test.go` is not red-checked: it keeps the behaviour it had, and the stand-in's refusal branch it relies on is covered by the contract test's `ToAnAgentOfTheHubThatIsNoOrch` row.
- F4 and F8 add no test.

Gates: `lym gate test --guards` over `internal/creelcli`, `internal/creelengine`, `cmd/lym`, `lymnet/peerservice`, `lymnet/testkit/netkit` and `lymnet/farmwire` passed, and `lym gate test --guards ./internal/creelengine` passed again after the last doc edit.
`lym loom lint-comments` answers `ok`.

## Self-check

The three forks returned reports, saved as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, no findings.
- fix-code-consistency, LOW, `internal/creelengine/doc.go:547` does not say a peer-refused message stays returned: fixed with one sentence in that doc.
- fix-proposal, LOW, a mistyped shortname now waits for the hour and its return reason `bridge-unsettled` points at the relay: disputed, `every fix worse`.
  The refusal it replaces returned a message for good that the relay could still carry, which is the defect F3 names.
- fix-proposal, LOW, the credit above the burst lets about as many offer frames through as the host call took seconds: disputed, `every fix worse`.
  Not crediting the wait ends the link on a slow host, which is the defect F4 names, and the release receive already credits the same way.

## Disputed

- Fork finding of fix-proposal on F3, `every fix worse`.
  A refusal for good on a failed lookup returns a message that the relay's inbound path, which routes by channel and needs no lookup, would still carry, and tells the sender the receiving creel refused it, which is false.
  Evidence: `internal/creelcli/peermail.go:144-150`, `internal/creelengine/machinemail.go:252-257`.
- Fork finding of fix-proposal on F4, `every fix worse`.
  Evidence: `lymnet/peerservice/link.go:88-92` and the release case of `takeFrame` in `lymnet/peerservice/link.go`, which credit the same way.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
