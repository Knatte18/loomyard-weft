---
round: 1
focus:
  - "internal/machinecli/farmserver.go startOwnUserServer: is len(peer.Hubs) > 0 on some record.Peers the same test the rest of the code uses for 'this machine serves that peer's hub'? Check how peerengine, the farm server and the peer service read accepted hubs, peer mode and any other per-peer state."
  - "A machine that accepts its first hub after `lym machine start` ran, or with no start since: which verb or service starts the own-user farm server then, and did it ever depend on the start having brought the server up with no accepted hub?"
  - "Goal line 'starts no farm server on a machine that serves no peer': check every other path the start takes (other record modes, the peer service, other callers of the farm server start or of its swap probe) for a probe or failed part that still reaches such a machine."
  - "Other prose that states when the start brings up the farm server (help texts, doc.go files, docs, comments) against the new condition."
  - "internal/machinecli/cli.go Long help, rewritten to fit a length cap in the second commit: does the shortened text still say what the user needs and stay true, and do the commit messages account for what was dropped?"
  - "internal/machinecli/start_test.go: do the changed cases still each fail for the reason their names give, now that serveOwnUser writes a peer record?"
---

Seeded from the decision record (Goal only) and the diff of the two commits. No round has been reviewed yet.
