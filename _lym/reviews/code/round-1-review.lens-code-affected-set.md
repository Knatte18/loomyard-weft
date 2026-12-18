```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked everything outside the touched lines that the diff's changes force, for each change.

**Per change: the set I found, covered or not**

1. **`requireBridgeProgram` renamed to `requireMachineCarrier`, with new refusal text ("only X or Y … is neither").**
   - Callers: the take, report, settle and deliver verbs in `machinemail.go` and `machineinbound.go` are all updated. No other caller remains; the grep found no `requireBridgeProgram`.
   - Assertions: the `TestStore_MachineOutbound` row now wants both `ly:SLACK` and `ly:PEER` named. Covered.
   - No test or doc asserts the old "is not it" text. Covered.
   - The GoClient doc comments at `internal/creelcli/goclient.go:302,309,316,323,330` still say "Only the relay's program client may take/report/settle/deliver". Not covered (F4).
2. **`PEER` takes on the carrier role, and "both carriers are handed every pending message".**
   - `creelengine/doc.go`, the `machinemail.go` and `machineinbound.go` doc comments and `slackengine/doc.go` are updated. Covered.
   - The `MachineOutbound` doc at `internal/creelengine/machinemail.go:54` still says "as a take hands it to the relay". Not covered (F4).
   - The `machineHoldWayForward` `MachineUnsettled` text points at the Slack relay. It is still true, since the relay is everyone's fallback. Covered.
3. **New frame types `FramePeerMail` (28) and `FramePeerMailAck` (29), new `PeerMail`/`PeerMailAck` types and the `PeerLink.Mail` field.**
   - The frame-value and JSON-tag pins in `lymnet/farmwire/pairing_test.go` are updated. Covered.
   - `docs/overview.md:312` describes farmwire generally. Covered.
   - The `# Peer exchange` section of `lymnet/farmwire/doc.go:158-161` says an open link carries offer, link and release frames and "A link ends on any other frame". It is not updated. Not covered (F3).
4. **New `peerservice.MachineMail` interface and `Discovery.Mail` field.**
   - Wiring is covered: `farmserve.Host.Mail`, `farmserve/doc.go`, `cmd/lym/farm.go`, the `peerservice/doc.go` `# Mail` section, and the "What crosses into the module" list in `pattern/PATTERN-network-module.md`.
   - The network-module Rule line in `pattern/PATTERN-network-module.md:9` and the `PATTERN.md:8` entry still say lym reaches the module through its API and "two interfaces". The module's crossing list now holds three: `farmjob.Jobs`, `peerservice.HubFacts` and `peerservice.MachineMail`. Not covered (F1).
   - The `lymnet/peerservice/link.go:1` file header still says the link "carries fresh offers both ways". Not covered (F4).
5. **New stand-in `netkit.StandInMachineMail`.**
   - Its contract test is added, and `netkit/doc.go` and `pattern/PATTERN-test-stand-ins.md` are updated.
   - That pattern file now carries an exception, "Its take and settle of outbound letters is held by review alone". This contradicts its own section rule at `pattern/PATTERN-test-stand-ins.md:41` ("a contract test of lym holds each to the real module") and the `PATTERN.md` entry ("bar `lymnet`'s contract-tested ones"). Not covered (F2).
6. **Farm route guard allowlist gains `internal/creelcli/` and `lymnet/testkit/netkit/`.**
   - `pattern/PATTERN-gate-farm.md:12` says `TestFarmRunRoute` holds the run route. The new keys carry no tier run, so the rule's text stays true. Covered.
7. **The meeting record's `Mail` field, read by `slackengine` through `peerservice.ReadMeetings`.**
   - The only reader is the relay, through the module's own reader. The integration test asserts the field. Covered.
8. **`PATTERN-agent-addressing` Rule text.**
   - The Trust and relay and Across machines rules are rewritten.
   - The Slack boundary clause still says "creel hands a `<machine>::` post to the relay, which alone posts it to Slack". It is still true, since the relay is handed every pending message and alone posts to Slack. Covered.
   - The `PATTERN.md:65` summary needs no change. Covered.
9. **`docs/overview.md`.** The peerservice and creelcli lines are updated. The slackengine line (`docs/overview.md:463`) and the creel prose never described the machine-mail bridge before this diff, so the diff forces no change there. Covered.
10. **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers exist, and none is needed: the record asks for no bug fix and no test is loosened. Covered.
11. **Declared PATTERN changes.** The directive declares none, so this check raises nothing. The diff does not edit `PATTERN.md`, but it does rewrite Rule lines in three `pattern/` background files; F1 and F2 cover what that leaves inconsistent.

**Findings**

- **F1 — BLOCKING, class `design`.** `pattern/PATTERN-network-module.md:9` and `PATTERN.md:8`.
  - Summary: the network-module rule still says lym reaches `lymnet` through "its two interfaces", while the diff adds a third crossing, `peerservice.MachineMail`. The listed constraint's text no longer holds for the code, and no declared PATTERN change rewords it.
  - Evidence: `pattern/PATTERN-network-module.md:9` (Rule line) against `:37-45`, the "What crosses into the module" list now holding Jobs, HubFacts and MachineMail; `PATTERN.md:8`.
  - Fix: reword the rule and the `PATTERN.md` entry to "its interfaces", or name all three. This is a PATTERN change for the parent to declare.
- **F2 — MEDIUM, class `consistency`.** `pattern/PATTERN-test-stand-ins.md:45-47`.
  - Summary: the new bullet exempts the stand-in's `Outbound` and `Settle` from the contract test ("held by review alone"). The section opens with "a contract test of lym holds each to the real module", and the `PATTERN.md` entry admits only "contract-tested" `lymnet` stand-ins.
  - Evidence: `pattern/PATTERN-test-stand-ins.md:41` against `:45-47`; `PATTERN.md:81`.
  - Fix: extend `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` to compare the carrier's `Outbound` and `Settle` with the stand-in's over a posted machine message, then drop the exception.
- **F3 — LOW, class `consistency`.** `lymnet/farmwire/doc.go:158-161`.
  - Summary: the protocol doc still lists an open link's frames as offer, link and release only, and says "A link ends on any other frame". `FramePeerMail` and `FramePeerMailAck` now travel on an open link between sides that set `PeerLink.Mail`.
  - Evidence: `lymnet/farmwire/doc.go:158-161`; `lymnet/farmwire/messages.go`, new frames 28 and 29.
- **F4 — LOW, class `consistency`.** Three doc comments still describe the relay as the sole carrier, or the link as carrying offers alone:
  - `internal/creelcli/goclient.go:302,309,316,323,330` ("Only the relay's program client may …"), though the `PEER` program client now does the same.
  - `internal/creelengine/machinemail.go:54` ("as a take hands it to the relay").
  - `lymnet/peerservice/link.go:1` ("carries fresh offers both ways"), though the link now also carries mail.

I created no throwaway repository.

Tool calls:
1. A repo-wide grep for relay-only wording and the old helper name: my context had only the changed hunks, not other files' text.
2. A grep of `docs/overview.md` and the creelcli sources for machine-mail prose: to find docs describing the changed behaviour.
3. A read of `docs/overview.md:1295-1345` and the lymnet tree lines: to check whether the creel and slack prose there names the relay as the only route.
4. A grep for import guards on the peer packages, plus the farmwire doc: to find guard tests and protocol docs the new frames and imports touch.
5. A read of the `cmd/lym/daemonwakeups_test.go` peerservice entries and `lymnet/farmwire/doc.go:150-175`: to check the wait guard's file list and the protocol doc's wording for an open link.
6. A grep of `docs/overview.md` lymnet entries and peerservice link-frame wording: to check the farmwire and netkit overview lines and the link file header.
