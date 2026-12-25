---
round: 2
focus:
  - "In internal/gatecli/farmroute.go (handOver and its callers placeRun and rerunOnPeer) with lostBriefly in internal/gatecli/farmchoice.go: when a draining listener withdraws a lease and the peer is back on a new connection before the call notices, does the peer stay a candidate, and do the retry loops still end?"
  - "In placeTier and namePassedOver (internal/gatecli/farmchoice.go): does each line saying a run goes to another host match where the run then goes, including with a single peer and a call kept off this machine?"
  - "In settleLiveFixer (internal/gatecli/detachfixer.go) and contentDigest (internal/gatecli/fixerchanges.go): on every path where a cold fixer stops, fails its wait or succeeds, with the card fixer on or off, are the files it changed reported, including a path whose parent directory became a file?"
  - "Do the statements in internal/gatecli/farmdoc.go, docs/gate-farm.md, the SleepSlack comment in internal/gateslot/baseline.go and the RunRecord.ToolchainCrash doc in internal/gateslot/runlog.go agree with what the code does?"
---
