---
round: 1
entries:
  - key: connected-farm-not-chosen-peer-takes-runs
    status: closed
    finding: F1
    reason: "65e73f169 and 3e49dee4d: Pairing.Farm is echoed in Hello.PeerName; listenerLeaser.Farm refuses a farm of another or no peer, startFarmOverSSH compares it, the listener turns it away and drains on DrainPeerMoved, and tier1 step stayWhenAnotherPeerIsChosen covers it."
  - key: barred-hub-takes-unlisted-paired-farm
    status: closed
    finding: F2
    reason: "65e73f169 and 3e49dee4d: runFarmPair and joinFarmInBackground take the paired machine only with gate.farm.peers empty, and TestFarmPair has the unapproved-listed-peer row; dropping PeerNoneApproved leaves a hub that lists peers barred from it."
  - key: own-user-mode-freezes-farm-policy-file
    status: closed
    finding: F3
    reason: "65e73f169: writePolicy writes the file on a farm-user machine with a policy directory in every mode, and TestPolicyFileFollowsEveryChange has the own-user revoke and serve off row."
  - key: old-layout-tree-store-stops-trim
    status: closed
    finding: F4
    reason: "bf346fe8b: ramRoot.sweep runs sweepEarlierStores, which removes each trees/ entry holding .git or the tree list file, covered by TestSweepRemovesATreeStoreAnEarlierBuildKept."
  - key: tests-stand-in-for-peerengine-record-and-policy
    status: closed
    finding: F5
    reason: "65e73f169: writeSenderRecord and farmkit.PolicyFile and WritePolicy go through MakeOffer, Approve, Revoke and SetServing (internal/testkit/farmkit/peers.go), and TestChoosePeerFarm makes the record unreadable with permkit.Chmod."
  - key: policy-recheck-loop-never-backs-off
    status: closed
    finding: F6
    reason: "65e73f169: reportQueue watches the policy file through internal/fswatch, doubles its timer to a minute while unchanged, rereads no sooner than a second after the last read, and the loop is listed in PATTERN-daemon-wakeups.md and its test."
---
