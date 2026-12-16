---
round: 2
focus:
  - "internal/gatecli/farmssh.go farmHubRecords and the step-9 `hub_path` grep in farmSetupScript: check that the state base, the lym directory name and the hubs record key come from named constants shared with internal/standalonestate and internal/hubregistry, and that a test ties the key constant to the JSON tag of hubregistry's HubPath field."
  - "internal/gatecli/farmssh.go step 9 of farmSetupScript (the `lymfarm watch` window loop): check that the retry sleep backs off while `lym farm watch` keeps failing and resets after a successful run, and that pattern/PATTERN-daemon-wakeups.md lists this wait if the loop is still unbounded."
  - "internal/farmserve/serve.go serveStored and internal/farmserve/peers.go callerNames, peerruns.go peerRuns and keepPeerRuns: check that the way a farm-user server gets a deployed release, and the way a run of a pairing with no peer name is shown, match what docs/gate-farm.md and the `lym farm watch` output say."
  - "internal/viewcli/farm.go readFarm and internal/hubview/farm.go farmPanel.Render: check that the peers read before an error survive on each error return, and that the compact tile's description in the Render comment and docs/hub-view.md matches templates/farm.html."
---
