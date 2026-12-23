---
round: 2
focus:
  - "In lymnet/farmlisten/socket.go (serveClient, readPeer's error branch, socketPeer, exitedPeerRefusal) and lymnet/farmlisten/repin.go (answerRepin): does a lease or a repin outside a tent get the same answer as at base 60beb0e38a9c128a58297dcdbca1a4e447dce197, including when the peer cannot be read, and on a kernel or platform without SO_PEERPIDFD? Do lymnet/farmlisten/doc.go (section Gate calls), pattern/PATTERN-gate-farm.md (section Gate calls on the listener's socket) and _lym/landing/summary.md state what the code does?"
  - "Does _lym/landing/summary.md, section To check by hand, account truthfully for which tests the verify gate ran and which changed tests it left out, in cmd/lym and internal/gatecli?"
  - "In internal/configengine (layers.go, doc.go, layers_test.go), internal/creelconfig/config.go and pattern/PATTERN-config-layers.md: do the config categories, their comments, tests and pattern text match what lym still does, and do the local and worktree layers still refuse executable, sourced-file and retired keys as before, with the default-layer way forward still tested?"
  - "Do any docs or comments still name a removed symbol or explain code by tenting or confinement that lym no longer starts? Look at internal/reedengine/doc.go (ServerPanes), internal/proc/processscope.go, and internal/shuttleengine/claudeengine (doc.go sections on resume and the session prober, resume.go liveHolder)."
---
