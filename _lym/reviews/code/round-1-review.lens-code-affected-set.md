```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I found what calls, reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Per change: the affected set and whether it is covered**

1. **`senderTented` no longer uses the hub's switch for a strand sender** (`internal/creelengine/tenting.go`)
   - `resolve` in `server.go:352` stamps `Sender.Tented`; covered, no signature change.
   - `placementChecked` in `server.go:319` was changed in the same diff; covered.
   - Rule text: `creelengine/doc.go:72-89`, the `Tenting.HubTenting` comment at `tenting.go:20-22`, and `pattern/PATTERN-agent-addressing.md:8-14` were all updated; covered.
   - `PATTERN.md:60` index line ("never tented to untented but mail to own hub's orch") is still accurate; covered.
   - `pattern/PATTERN-tent-exits.md:43` points to `PATTERN-agent-addressing` and still holds; covered.
   - `internal/creelcli/doc.go:109-110` is **not covered**: finding 1.
   - Slack budget (`spendSlackBudget`, `crossmachine.go`): a tenting hub's untented orch is now uncounted. `PATTERN-tent-exits.md:40` words this by sender tenting, so it is consistent; covered.
   - Tests: `TestDaemon_TentedSenderMail` rows were rewritten. No other `_test.go` in `internal/creelengine` sets a tenting fake. Nothing else checks `hubOn`: `peerengine`, `gatecli` and `creelcli/tenting_test.go` test their own tenting and not this rule. Covered.

2. **`placementChecked` now checks an untented strand sender while tenting is on or unreadable** (`server.go`)
   - Its one caller, `resolve` (`server.go:353`), and the `resolve` doc at `server.go:336` ("a placementChecked peer") still hold; covered.
   - `creelengine/doc.go:83-86` was updated; covered.
   - `creelcli/doc.go:109-110` is **not covered**: finding 1.
   - The new test row `AnUntentedStrandOfATentingHubWhoseIdentityRecordsCannotBeReadIsRefused` covers it.

3. **New `tentedReceiverWayForward`**
   - Its callers, `noticeReturnedLocked` (`outbound.go:167`) and `DeliverMachine` (`machineinbound.go:147`), both pass the sender's hub shortname, the sender's full name and the receiver; covered.
   - `noticeReturnedLocked` is reached from `settleReturned` (`outbound.go:150`) and `machinemail.go:227`. The machinemail path only takes the `codeTentedReceiver` case if that reason comes back on a machine message; its wording is still valid there; covered.
   - Docs at `outbound.go:160-161`, `machineinbound.go:55-56`, `doc.go:103-104` and `PATTERN-agent-addressing.md:24-25` were updated; covered.
   - Tests: `TestDaemon_CrossHubTentedMail` covers an orch receiver and a non-orch receiver. `TestStore_TentedMachineMail` covers the case where the sender is its own hub's orch; covered.

4. **`refuseTentedInject` loses its `isText` parameter; `postAsMailWayForward` wording changed**
   - Its only caller is `verbs.go:1059`, updated; grep found no other caller; covered.
   - Docs at `doc.go:94-95` and `PATTERN-agent-addressing.md:20` were updated; covered.
   - A new test row covers the command inject; covered.

5. **Study preamble and index** (`docs/research`)
   - The `area-trial-lyt-steps-4-7.md` preamble and its `README.md` index entry were updated together, as `PATTERN-research-preamble` asks; covered.
   - The parent study `area-trial-lyt.md` does not report this finding, so it needs no edit; covered.

6. **Test helpers**
   - `TestDaemon_CrossHubTentedMail` stopped calling `hubPair.pending`. That helper still has callers in `crosshub_test.go` and `outbound_test.go`, so nothing is left unused; covered.

**Rubric checks**
- **Declared PATTERN changes:** the directive renders no declared-changes list, so this check raises nothing. The `Held by` tests named in `PATTERN-agent-addressing` all still exist.
- **Stencil wording:** no stencil changed, and none carries this wording.
- **Commits and departures:** `6e8f6e0e` carries a `Root-Cause:` trailer naming the defect the diff removes (`senderTented` judging a strand by `HubTenting`). There is no `Pattern-Departure:` trailer, and none is needed. Commit `d7a66049` adds an identity record to a test fixture and loosens no assertion.

**Findings**

- **Finding 1**
  - severity: LOW
  - class: consistency
  - location: `internal/creelcli/doc.go:109-110`
  - summary: The package doc still says the daemon places only a tented sender, plus a program or EXTERNAL sender in no strand pane while the hub's tenting is on or unreadable. It leaves out the untented strand sender that `placementChecked` now also checks under that condition. The doc now disagrees with `server.go:326-332` and `creelengine/doc.go:83-86`.
  - evidence: `internal/creelcli/doc.go:109-110`; `internal/creelengine/server.go:319-333`

**Tool calls**
1. Grepped the repo for old tented-rule wording and `PATTERN-agent-addressing` references, to find docs and rules outside the diff.
2. Read `creelcli/doc.go:100-118` and `server.go:55-62`, and listed files mentioning tented senders, to check the descriptions the first grep pointed to.
3. Grepped `docs/overview.md`, `crossmachine.go`, `receive.go`, `protocol.go` and `PATTERN-tent-exits.md`, to check other descriptions of tented mail.
4. Grepped `creelengine` tests and stencils for tenting-fake use and way-forward wording, to find other test or stencil readers.
5. Grepped all test files and markdown for `hubOn`, `HubTenting`, `placementChecked` and tented wording, because the previous search was too narrow.
6. Grepped the two research studies and read `area-trial-lyt.md`'s preamble, to check what `PATTERN-research-preamble` asks of the parent study.
7. Grepped for `hubPair.pending` callers, to confirm the test change left no unused helper. This is one call over the cap of 6.

I created no throwaway repositories.
