---
round: 2
focus:
  - "Sender routing: in internal/gatecli/farmroute.go (listenerLeaser.Farm), internal/gatecli/farmssh.go (startFarmOverSSH) and internal/gatecli/farm.go (listenerDrainCause, with farmcore.DrainFacts), can a connected farm that is not the hub's chosen peer still receive its runs under either transport, after a sender revoke or a change of gate.farm.peers? Where machine names are compared, are both sides the same identity?"
  - "Farm destination choice: in internal/gatecli/pair.go (runFarmPair) and internal/gatecli/farmssh.go (joinFarmInBackground), which destination is checked, started and written to gate.farm.ssh when the listed peers are unapproved, and when --ssh differs from the chosen peer's destination?"
  - "Server-side approval: does every peer verb that changes approvals, caps or serving reach the file the farm server reads in each machine mode (internal/peerengine/policy.go, writePolicy)? Does a lease queued in internal/farmserve/connection.go (answerLease) respect the cap and serving state at grant time, and what do a refused peer's report (internal/farmserve/peers.go, queueReport) and a report with no slots (internal/gateslot/chooser.go, farmWait) lead to?"
  - "Waiting and upgrade: does the policy recheck in internal/farmserve/connection.go (reportQueue) meet PATTERN-daemon-wakeups, including when the policy directory does not exist? Does trim in internal/farmserve/ramroot.go work over a RAM root that still holds an earlier build's trees/<hub> stores?"
  - "Tests: do the tests in internal/gatecli, internal/farmserve and internal/testkit/farmkit create peerengine's record and policy through peerengine's own writers, as PATTERN-test-stand-ins asks? Would the cap and serving-off tests fail if the farm server's enforcement were removed?"
---

The entries follow the areas where this round's changes are expected.
