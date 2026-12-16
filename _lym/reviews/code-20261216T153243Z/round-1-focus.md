---
round: 1
focus:
  - "internal/creelcli/smoke_broker_gitshim_test.go (115 lines changed, mostly deleted) and smoke_broker_test.go, smoke_broker_hostruns_test.go: the goal asks for one broad flow over one hub, one tenter approval and one daemon. Settle whether the tented-caller-through-broker, tented merge steps on the host, and tented git through the shim are all still exercised as steps of a shared flow, or whether any path the old rigs reached lost its assertions."
  - "Tests still check what they say: in the folded tests (goclient_test.go, hookread_test.go, slackbridge_test.go, tenting_test.go), settle whether each merged test keeps every assertion of the narrow tests it replaced, and whether test names and comments still describe what is checked."
  - "Fixed waits and keep-warm cap waits: settle whether the diff replaced them with an existing or new test seam, or only shortened them, and whether any replacement can make a test pass without the waited-for behaviour happening."
  - "Dropped logged measurements: settle whether only log lines that assert nothing were removed, and whether any removed line carried a real check."
  - "pattern/PATTERN-strand-broker.md and pattern/PATTERN-tent-git-writes.md: settle whether the edits match the test restructuring, and whether they declare a change the code did not land or leave a stale reference to a removed test or rig name."
  - "Acceptance: settle whether the diff leaves any package_budget_exempt entry for internal/creelcli, and whether the shared hub and daemon setup is held to one place (smoke_helpers_test.go) without leaking state between steps."
---

Seed focus for round 1, drawn from the diff stat and the Goal section of the decision record. The record has no Rulings section.
