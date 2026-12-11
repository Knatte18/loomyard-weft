```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed signature, field, envelope shape and behaviour, I looked for what else reads or describes it, and whether the diff leaves any of those wrong.

**Per change: what reads or describes it, and whether it is covered**

1. **`MachineEnvelopeWidth(from, to)` gained `deliveredTo`.**
   - Callers: `widestMachineLine` (crossmachine.go:81), `verbs_test.go:433` (passes `""`) and `bridgemessage_test.go:126` (passes the delivered-to name). All three are updated.
   - The field order matches `FormatBridgeMessage`: reply-to, then delivered-to, then tented. The doc comment's line pattern is updated. Covered.
2. **`widestMachineLine` and `validateMachineLine` gained `deliveredTo`.**
   - Callers: `postMachine` (`""`), `replyAcrossMachinesLocked` (computed value) and `DeliverMachine` (`mail.DeliveredTo`). Covered.
3. **`machineOutboundEntry.DeliveredTo` in the journal fold.**
   - Writers and readers: `applyMachineOutbound` (fold.go:591), `applyCarried` (fold.go:685), `carryRecords` (fold.go:848) and `TakeMachineOutbound` (machinemail.go:135). Every path carries the field. Covered.
4. **`record.DeliveredTo` comment in journal.go.** The reworded comment holds for both hub-outbound and machine-outbound replies. Covered.
5. **New JSON field `MachineOutbound.delivered_to`.**
   - It travels through `machine-take`, and its one reader is `bridgeout.go` `sendOne`, which is updated.
   - No test drives `sendOne` with the field. That is finding 1.
6. **New JSON field `MachineMail.delivered_to`.**
   - It goes from the relay through `slackcli/wiring.go:463` and `creelcli/goclient.go:323` to `server.go:561` and `DeliverMachine`. The struct passes through unchanged, so nothing else needs editing.
   - Its producer is `bridgein.go:349` `deliver`, which is updated. No test drives it with the field. That is finding 1.
7. **The bridge envelope gained a `delivered-to=` field.**
   - Writer `FormatBridgeMessage` and parser `ParseBridgeMessage` are both updated. This is consistent with PATTERN-sole-parsers (sole writer and parser stay in `internal/slackengine`).
   - The other `ParseBridgeMessage` caller, `bridgein.go:746` `resyncChannel`, reads only `From` and `To`, so it is unaffected.
   - `slackengine/doc.go:39-42` is updated.
   - `bridgein_test.go:43` builds envelopes without the field, which is still valid.
   - The `ParseBridgeMessage` doc wording is ambiguous. That is finding 2.
8. **The reply guard in `DeliverMachine` changed.**
   - `creelengine/doc.go:489-494` and the `DeliverMachine` doc are updated.
   - The id-clash sentence at doc.go:485 (receiver, reply-to, post time, body) still matches the code at machineinbound.go:98, which does not compare `DeliveredTo`.
   - The test is `TestStore_MachineInbound`, with renamed and extended rows. Covered.
9. **`replyAcrossMachinesLocked` now journals `DeliveredTo`.**
   - Its doc is updated. Its test is `TestStore_MachineInbound` "AReplyToMachineMail…Take…". Covered.
10. **Rule documents.**
    - PATTERN-agent-addressing "Across machines" (only an orch replies, only to an orch, relay alone carries): the diff stays inside it, and no text there goes stale.
    - PATTERN-sole-parsers "Bridge envelope": still true.
    - docs/overview.md (line ~1127) describes cross-machine mail only in general terms, so nothing is stale.
    - No stencil mentions the machine reply guard; I grepped `internal/stencilstore` and `stencils`.
    - No declared PATTERN changes, so there is nothing to land.
11. **Commit messages.**
    - There are no `Pattern-Departure:` or `Loosened-Check:` trailers, and no loosening needs one: the width-bound test still checks the widest envelope, now with a delivered-to name.
    - Commit 759fa193 carries no `Root-Cause:` trailer. That is finding 3.
    - Commit da4282452 (docs link) comes from a verify gate failure, `_lym/kept/gatefix/Darn-Write-5-0/verify/report-1.md:8`; its scope is for the scope lens and the handler.

**Findings**

1. **MEDIUM, consistency.** `internal/slackengine/bridgein.go:361` and `internal/slackengine/bridgeout.go:503`: no test drives the relay with `DeliveredTo`.
   - Neither the in-path (`deliver` passing `envelope.DeliveredTo` into `MachineMail`) nor the out-path (`sendOne` copying `message.DeliveredTo` into the envelope) is exercised.
   - Dropping either assignment would bring back the original defect, a forwardee's reply refused and the wait never ending, and every test would still pass.
   - Evidence: grep of `bridgein_test.go` and `bridgeout_test.go` finds no `DeliveredTo` or `delivered-to`; the only envelope builder is at `bridgein_test.go:43`, with reply-to only.
   - The tests cover the parser alone (`bridgemessage_test.go:57-62`) and creel alone (`machinemail_test.go:293-305`, `464-479`).
   - Fix: add a delivered-to row to the existing bridge-in delivery test and a delivered-to message to the bridge-out send test, rather than adding new tests.
2. **NIT, consistency.** `internal/slackengine/bridgemessage.go:424`: the sentence "An optional `delivered-to=` may follow a reply-to, and nothing else." can be read as nothing may follow delivered-to.
   - That contradicts the accepted `delivered-to=… tented=1` order, which `bridgemessage_test.go:463` pins.
   - The intended meaning is that only a reply-to may come before it.
   - Fix: reword, e.g. "An optional `delivered-to=` follows a reply-to, never another field, before any `tented=1`."
3. **LOW, consistency.** Commit 759fa193 has no `Root-Cause:` trailer.
   - The goal describes a defect: a forwardee's reply is refused, so the asker's wait never ends (decision-record.md, `## Goal`, first paragraph).
   - The rubric's "Root cause of a bug fix" bullet requires the trailer when a decision record alone asks for a bug fix.
   - The handler should judge whether this goal is a bug fix or a gap closed as a feature.
   - Fix: a new commit (no amend) whose `Root-Cause:` trailer names the reply guard comparing `sent.To` with `mail.Sender` and the envelope carrying no delivered-to orch.

**Tool calls**
1. Grepped the repo for the envelope format (`reply-to=&lt;id&gt;`, `tented=1`, `[lym-bridge]`) and `delivered-to` in docs, patterns and stencils, to find documents describing the changed shape; the manifest named none outside the diff.
2. Grepped `docs/overview.md`, `creelengine/doc.go`, the stencils and `slackengine/doc.go` for the machine reply and forward rules, to check whether their wording went stale.
3. Read `creelengine/doc.go` 440-495 and `docs/overview.md` 1118-1135, and grepped relay tests and other `MachineMail`/`MachineOutbound` producers and transports, for the full doc sections and the protocol hop beyond the manifest.

I created no throwaway repositories.
