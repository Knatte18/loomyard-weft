```yaml
lens: row-validity
outcome: reported
```

Task: row-validity lens over the 12-card plan. Defects only.

1. **MEDIUM: card 8, D11 row "a farm-user machine whose pin makes the setup script lacking".** The row passes with the feature missing.
   - `newHarness` sets no `SetupRecordDir` and seeds no setup record. `staleSetupReason` then answers "it has not run on this machine" whatever the key is, so the script is lacking with or without a pin.
   - Fix: seed a setup record at the current revision, port and packages that holds another key or none. Then assert the key reason, best in `TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`.
   - Evidence: `internal/peercli/cli_test.go:80-98`, `lymnet/peerengine#LackingRootSteps`, `lymnet/peerengine#staleSetupReason`.

2. **MEDIUM: cards 8 and 10, unlisted helper `lymnet/peerengine_test#writeSetupRecordFile`.** It takes only a revision and a port.
   - Card 8 makes a setup record with another key stale, and card 10 makes one without `Farm` lack the Windows script on a farming machine.
   - Existing rows that expect no lacking step then need both new members, which this helper cannot write. No card lists it.
   - Neither card says what an empty key or a missing `Farm` means at the current revision.
   - Evidence: `lymnet/peerengine/start_test.go:27`, used by `LackingRows` at `:335`.

3. **MEDIUM: card 7, meeting row "one with no join do not link".** The row fails its own cleanup.
   - From card 5, `Discovery.Run` returns `ErrNotJoined` on an unjoined machine. The shared helper `run` reports any non-nil return as a test error.
   - `startPair` also waits on `betaAfter.next(t)`, which is fatal if the unjoined service returns before it asks for a timer.
   - Neither card 5 nor card 7 lists `lymnet/peerservice_test#run`.
   - Evidence: `lymnet/peerservice/discovery_test.go`, `lymnet/peerservice_test#run`; `lymnet/peerservice/meeting_integration_test.go`, `lymnet/peerservice_test#startPair`.

4. **MEDIUM: card 6, D8 and the criterion "a blocked machine's next call is refused and names the block".** The order of `Admit` hides the block in a common case.
   - Card 5 puts the farm-half-off check first, and card 6 places `AdmitPeerBlocked` only before `AdmitPeerUncovered`.
   - Blocking the last machine `--farm-for` names drops the farm half. That machine's next lease then gets the farm-half refusal, which names `lym peer join --farm-for <sender>` and not the block.
   - The planned `TestAdmit` row "a blocked peer" stays green, since nothing says it also has the farm half off.
   - Fix: check the block first, and give the row both facts.
   - Evidence: `lymnet/farmcore#Admit`; card 5 "Farm", card 6 "`AdmitPeerBlocked` comes before `AdmitPeerUncovered`".

5. **MEDIUM: card 7, meeting row "a blocked machine that comes back under a new name … is told of the block by its key".** The exchange as specified may not deliver a usable block.
   - The answering side picks its key by the claimed key's *entry*, but a block has dropped that entry. It falls back to a fresh key for the new name.
   - The caller still holds the blocker's old key as `Proven`, so its own `LearnPeer` refuses the blocker under rule 3 (known name, other key).
   - The card does not say whether `RecordBlockedBy` still applies then, so the row's assertion on the caller is undefined.
   - Fix: pick the answering key through `Blocked` too, by the blocked entry's name, and state what the row asserts on the caller.
   - Evidence: card 7 "The exchange" and rule 3; `lymnet/peerengine#DiscoveryKey` makes a key per name.

6. **LOW: card 3, new `TestScheduler` subtest "one sender fills the pool, a second sender's request waits, and it is granted once a run ends".** It repeats `ASecondRequestWaitsForTheRelease`.
   - With shares gone the scheduler does not tell senders apart for the pool, so both take the same branch. Two senders under one pool is already in the renamed pool test.
   - Fix: drop the subtest, or give the existing one two callers.
   - Evidence: `lymnet/farmserve/scheduler_test.go:269`.

7. **LOW: card 9, `TestPolicyFileFollowsEveryChange` row for the rename of an SSH-linked machine.** It is in the wrong table and can pass or fail for the wrong reason.
   - `TestLearningAPeerFollowsItsProvenKey` already has the rename row, so the key-line assertion belongs there.
   - `SyncLinkLine` returns nil with no work while `AuthorizedKeys` or `Lym` is empty, and the card does not say the row sets them. An existing subtest has to set `dirs.Lym` itself.
   - Evidence: `lymnet/peerengine#SyncLinkLine`; `lymnet/peerengine/peerengine_test.go:868`.

8. **LOW: card 7, `Sighting` holds "whether the key was proved".** No planned caller passes false, since the exchange calls `LearnPeer` only after both proofs.
   - A row for an unproven sighting would test an input production never gives. Card 8's unproven entries come from `Join`, not from a sighting.
   - Fix: drop the member and have `LearnPeer` take proved keys only. The rows on an entry not yet proven then seed that entry.
   - Evidence: card 7 "After the proofs each side calls `LearnPeer`"; card 8 "`Join` adds each as an entry with `Proven` false".

9. **LOW: card 7, helper type `lymnet/peerservice_test#meetingState` is not listed.** `Meeting.Approves` goes, and this struct's `approves` field and every literal of it go with it. The card lists only `meetingsOf` and `wantMeetings`.
   - Evidence: `lymnet/peerservice/meeting_integration_test.go`, `lymnet/peerservice_test#meetingState`.

10. **LOW: card 7, subtest `EndsAnExchangeWhoseOfferNamesAnotherMachineThanTheHello` has no stated fate.** The card says the "other subtests become rows of" a list that does not hold it, while `readPeerOffer` and its name check stay.
    - Fix: name it as kept, or as dropped with the reason.
    - Evidence: `lymnet/peerservice/meeting_integration_test.go:662`, `lymnet/peerservice#readPeerOffer`.

11. **LOW: card 10, `TestPeerJoin` WSL rows depend on whether the test host has `tailscale`.** The join's condition reads "no `tailscale` of its own", and the card names no `deps` seam for `tailnet.Installed`.
    - On a developer machine with `tailscale`, the script branch would never be reached.
    - Fix: name the seam and its `newHarness` value.
    - Evidence: `internal/peercli/cli_test.go:101-122`; card 10 "The join".

12. **LOW: card 9, the replaced key in `AdmitPeer` has no row.** "A changed key under a known name is taken here … the entry's join flags then drop" is where a kept `Farmed` or `TrustOrch` would give a new key the old grants.
    - Fix: one more row in the two-harness flow of `TestPeerJoin`, joining again with a new key and asserting both flags are gone.
    - Evidence: card 9 "`AdmitPeer` records the entry…" and its Tests list.

Tool calls:
- `lymnet/peerservice/meeting_integration_test.go` helpers and subtest names: my context held only their names.
- `internal/peercli` harness, `TestPeerJoin` and `TestPeerLinkRefusesAllButAnApprovedPeersHub`: the bodies were lost at compaction.
- `lymnet/peerservice/discovery_test.go` helpers, plus test and subtest names in `peerengine` and the scheduler tests: my context held only glyph names.
- `internal/machinecli/start_test.go` farm-start rows, `TestPolicyFileFollowsEveryChange` and the systemd stand-in's cases: the bodies were not in my context.
