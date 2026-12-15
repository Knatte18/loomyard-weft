# Card 10 — peer-link-acceptance

**Create:**
- `plan:internal/gatecli#TestPeerLinkDecidesWhichRunsReachAFarm` -> `func TestPeerLinkDecidesWhichRunsReachAFarm(t *testing.T)`

**Uses:**
- `internal/gatecli#newFarmRig`
- `internal/gatecli#farmRig.startFarm`
- `internal/gatecli#farmRig.mustGate`
- `internal/gatecli#farmRig.awaitState`
- `internal/gatecli#farmRig.reconnect`
- `internal/gatecli#killServer`
- `plan:internal/gatecli#writeSenderRecord`
- `plan:internal/testkit/farmkit#PolicyFile`
- `plan:internal/testkit/farmkit#WritePolicy`
- `plan:internal/peerengine#Policy`

**After:**
- `9-sender-peer-routing`

**Intent:**
The D1, D3 and D4 acceptance criterion as one tier1 test through `internal/testkit/farmkit`.
It is a top-level test on a rig of its own, not a subtest of `TestFarmLeaseFlowsOnOneLiveFarm`, because its steps turn the hub's farm switch off and on and rewrite both machines' approvals and the server's policy, which would change the farm every subtest there relies on.
It starts the farm once through `farmRig.startFarm`, passing `-test-policy` naming a `farmkit.PolicyFile` after the kit's own so it wins, and `-test-policy-recheck 1s`; between gate calls it rewrites the sender record through `writeSenderRecord` and the server's policy in place through `farmkit.WritePolicy`, which the running server reads at its next lease and recheck.
Each step asserts where the tier ran from the call's output and, for a server refusal, the listener record's `Queue.Refusal` and `RefusedSince`:
- the hub's switch off: the run stays here, whatever is approved;
- the switch on, `gate.farm.peers` naming another machine and `gate.farm.ssh` matching no entry: here, naming the unapproved peers;
- no sender approval: here, naming the approvals and the peer setup script;
- `gate.farm.ssh` matched by zero, then by two approved entries, with `gate.farm.peers` unset: here, naming `gate.farm.peers` as the way forward;
- both sides approve, the server's policy accepting `farmkit.Peer` for `farmkit.Origin` with a cap of 1 on a two-slot server: the run goes to the farm whose entry's SSH destination equals `gate.farm.ssh`, and the listener's `Queue.Slots` is 1;
- a run of the blocking fixture holding the peer's one slot: a second call stays here, the peer being at its cap, and the first run finishes on the farm;
- the policy accepting another origin, then not naming the peer: here, with the listener's refusal cause naming each; across two calls under one refusal `RefusedSince` stays the time first reported;
- a blocking run holding the slot while the policy turns serving off: a second call stays here naming `lym peer serve on`, and the first run finishes on the farm;
- serving on again: the next run reaches the farm once the listener's refusal has cleared;
- a policy file removed: a missing policy approves no peer, and the run stays here;
- a revoke on the sender, then, with the sender approving again, a revoke on the server: each sends the next run here again;
- a pairing file of an earlier build placed directly in the server's pairings directory, then the server ended with `killServer` and started again with `farmRig.reconnect` and the same flags: the file is gone after the start, with the server's stderr naming the approvals, and the stored pairing of this build is served.
It runs in `tier1` with the other farm flow tests.
