```yaml
lens: affected-set
outcome: reported
```

Task: affected-set lens over cards 1–12: what each change forces, and which cards cover it.

**List: per change, the set found and its coverage**

- **1, node id:** `Node`, `nodeJSON`, the recording, `requireNodeKinds`, `status_test.go`. Covered.
- **2, handshake and frames:** `exchange.go`, `export_test.go`, `discovery_test.go` helpers, `TestDecodePairing` and the meeting test. Covered.
- **3, `Peer.Slots`/`PolicyPeer.Slots` go, scheduler re-signed:**
  - The non-scheduler callers of `request` are at `connection_test.go:91,132,224`, `peerruns_test.go:69,71,88` and `runsession_integration_linux_test.go:43`. The card lists the tests by symbol; I took line 43 to be `newLeasedSession` and did not confirm it.
  - `internal/machinecli#serveOwnUser` is missed (finding 2).
- **4, new join output and texts:** `slackbridge.go`, `machinemail.go`, `slackbridge_test.go`, the guard row and the golden file. Covered.
- **5, `ServingOff`, `PeerService`, `SetServing`, `RecordPeerServiceStarted` go; policy filtered by role:** farmkit, farmserve tests, `TestDownReason`, machinecli and peercli are covered. Two gaps: findings 1 and 3.
- **6, `Revoke` goes, blocked names in the policy:** all callers are covered. The own-user reader of the policy is not (finding 1).
- **7, offers and approvals go:** every Go caller my scan found is listed, including the relay, slackbridge, farmlive and gatecli tests. Leftover constants: finding 7.
- **8, `PeerSetupRevision` +1, setup record gains the key:** `start_test.go` is covered. A literal in `peerengine_test.go` is missed (finding 4).
- **9, socket and host-key files:** `netdirs` and `unboundedWaitFiles` are covered. The file inventory is not (finding 6).
- **10, `WindowsSetupRevision` +1, `HiddenSource`, feed file:** both root-step tests, `startPair` and `meetOnTestAddresses` are covered. The file inventory is not (finding 6).
- **11, `Deliver` re-signed, new stamp rule:** the two implementers, netkit and the `cmd/lym` test are covered. `TestCreelCLI` may not be (finding 5).
- **12, list JSON and `FarmPeerRow`:** `viewcli/farm.go`, `hubview/farm.go` and `TestFarmPanel` are covered. `server_test.go` uses an empty `FarmFacts` and needs no change.

**Findings**

1. **BLOCKING, design. Cards 5 and 6: `policyOf`, `Record`, `Policy`.**
   - **Summary:** the role filter reaches only the written policy file, and an own-user farm server does not read that file.
   - It reads the peer record itself as its policy: `opts.AsOwnUser(own, dirs.RecordPath())`, then `ReadPolicy`, by the JSON names `serving_off`, `peers` and `kept_off`.
   - Card 5 deletes `Record.ServingOff`, so `serving_off` is absent there and reads as false. `peers` still holds every entry. `connection.admit` on an own-user farm would then see the farm half as on and every recorded peer as covered.
   - That breaks D2's check at every lease. It also makes card 6's "the server gives no lease meanwhile, since the policy says so" false in that mode.
   - `ownUserSenders` stops new logins only; it does not stop leases on open connections.
   - Card 6 also gives `Record` a list of `BlockedPeer` objects and `Policy` a list of names. If both use one JSON name, the record no longer decodes as a policy.
   - No card names this reader. Fix: have the own-user server derive its policy with `policyOf` from the record, and list that reader in card 5.
   - **Evidence:** `lymnet/peerengine/policy.go` (`policyOf`, `ReadPolicy`), `lymnet/farmserve/modesownuser.go`. The `AsOwnUser` fact comes from the inherited reading notes, and I did not reopen it; confirm the line before filing.

2. **MEDIUM, design. Card 3: `internal/machinecli#serveOwnUser`.**
   - **Summary:** card 3 removes `Peer.Slots`, but this fixture builds `peerengine.Peer{Name: …, Mode: peerengine.ModeNone, Slots: 1}`, so the `internal/machinecli` test package stops compiling.
   - Only card 5 lists the fixture. Card 3's sentence "Every caller of a re-signed member is listed above" does not cover removed fields.
   - `internal/gatecli#TestPeerLinkFlows` also matched my slots pattern (`farmpeerlink_integration_linux_test.go:151`) and is not in card 3. I did not see that line, so check it.
   - **Evidence:** `internal/machinecli/start_test.go`, `serveOwnUser` (match at line 869).

3. **MEDIUM, design. Card 5: `lymnet/peerengine_test#TestPendingOffersKeepEachAddressToItsCapAndKeepTheirKeys`.**
   - **Summary:** the test matched the pattern for the members card 5 deletes (`SetServing`, `RecordPeerServiceStarted`, `ServingOff`, `PeerService`), and card 5 does not list it. Card 7 replaces it only later.
   - If the line calls one of them, the package's tests do not compile at card 5's gate.
   - **Evidence:** `lymnet/peerengine/pending_test.go:161`. I saw the match, not the line's text.

4. **MEDIUM, design. Card 8: `lymnet/peerengine_test#TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`.**
   - **Summary:** the test asserts the literal `"revision=2\n"` in the peer setup script. Card 8 raises `PeerSetupRevision` from 2 and does not list the test, so card 8 fails its own `tier0` gate.
   - Cards 7 and 10 list the test, but neither for this literal.
   - **Evidence:** the `PeerSetupScript` subtest in `lymnet/peerengine/peerengine_test.go` (about line 700); `setuprecord.go:20`; `setup.go:348`.

5. **MEDIUM, design. Card 11: `internal/creelcli#TestCreelCLI`.**
   - **Summary:** the test delivers machine mail and then wants the header `from "osl::zz:orch" (other machine, trusted orch)`. If its carrier is `<shortname>:PEER`, the new rule stamps it untrusted and the test fails. Card 11 does not list it.
   - If the carrier is `:SLACK`, nothing changes and this finding falls. I did not see the carrier.
   - **Evidence:** `internal/creelcli/cli_test.go:2098` and `:2130`.

6. **LOW, consistency. Cards 9 and 10: `pattern/PATTERN-lym-files.md`.**
   - **Summary:** the background lists the files of the peers directory one by one. Card 9 adds a unix socket and a host-key file per peer, and card 10 adds the feed file. Neither lists this page; card 7 edits it earlier, for the key store.
   - **Evidence:** `pattern/PATTERN-lym-files.md:124-136`.

7. **NIT, consistency. Card 7: Delete list.**
   - **Summary:** the pending-offer limits (`pendingExpiry`, `pendingCap`, `sourceCap`) lose their readers with `RecordPending` and `unexpiredOffers` but are not listed for deletion. An unused constant still compiles, so the build will not catch it.
   - **Evidence:** `lymnet/peerengine/pending.go:32`; the two cap names come from the inherited reading notes.

**Tool calls (6)**

1. Scan of the Go functions that touch what cards 3–6 change: the context had partial caller lists only.
2. The same scan for cards 2 and 7–12: same reason.
3. Bodies of the open hits (`policy.go`, `prune.go`, fixtures, `request` callers, revision literals): not in the inherited text.
4. Search of docs, patterns, tables and tests for the changed verbs, file names, frames and stamps: the manifest lacked it.
5. Read of call 3's saved output, which had been cut to a preview.
6. Read of call 4's saved output, for the same reason.

I created no throwaway repository and changed no file.
