---
round: 2
focus:
  - "Relaunch kinds in the plan's broker rules card and runner card: for each kind the rules admit (replay, account relaunch, loom-resume, loom-driver), read the identity-record and held/unbound state the target strand has in the code (internal/reedengine/identity.go, reconcile.go, internal/shuttleengine/stop.go, internal/loomcli/resume.go). Settle whether the runner can serve every target the rules admit, and whether a parked live driver is reachable."
  - "The broker verb handler card in the creel daemon: read how the sender is placed (internal/creelengine/server.go, identity.go, internal/creelcli/delivery.go). Settle whether one task worktree's unreadable or malformed reed.json can block another caller's broker request, against the decision record's rule that reed.json is not read for placement."
  - "The runner card's arming of loom-driver, loom-resume and loom-step: read internal/loomcli/start.go, resume.go and wiring.go. Settle that every field the invoked functions read is set when the kind runs, and that the bootstrap lock and driver strand action the decision record names are carried."
  - "Card Intents that add code to files listed in cmd/lym/filelength_test.go (internal/reedengine/lifecycle.go, internal/reedengine/strand.go, internal/beamcli/dobbydeps.go): read the file's current line count against its ratchet or the 1000-line cap, and settle whether each card names an offsetting cut or a destination file for new code."
  - "Tests the cards plan, read against pattern/PATTERN-test-stand-ins.md and pattern/PATTERN-test-speed.md: settle whether any planned test replaces a repository module with a stand-in, and whether each test file holds functions of a single tier."
  - "Place rules in the strand broker rules card: read how identity records keep bindings after a server rebirth (internal/reedengine/identity.go) and settle whether a stale record in another worktree can refuse a caller whose own record matches."
  - "Record-pane mode in the reed engine card: list every site in internal/reedengine that kills panes from reed.json pane ids (strand.go, replace.go, spawn.go, hold.go) and settle whether the plan's claim about which kills come from the identity record holds for each."
  - "Gated-kind runners (webster, loom): read internal/webstercli/run.go and the loom wiring, and settle whether the plan's required-tenter claim and the post-run fabric sync match what a brokered run does compared with the same verb in a fresh process."
---

Round 1 raised blocking issues in the relaunch kinds, sender placement and arming. The entries above name the code to read for each area. Round 2 should review the changed plan text from scratch.
