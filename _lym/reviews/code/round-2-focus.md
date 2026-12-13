---
round: 2
focus:
  - "internal/farmlisten/peer_linux.go#readPeer and internal/farmlisten/socket.go#serveClient and #peerRefusal: does the process judged for the namespace and the placement stay the one that connected, however long the caller delays its first message or if it exits and its pid is reused, as the decision record's judgement as creel judges asks? Compare internal/creelengine/peer_linux.go#readPeer and the gone checks in internal/creelengine/server.go, and settle what happens on a reaped peer, on a kernel with no SO_PEERPIDFD, and to any descriptor the listener holds."
  - "internal/gatecli/farm.go#runFarmListen: the namespace judgement holds only for a listener outside every tent. Can `lym gate farm listen` be started inside a tent, and does any legitimate start path (startFarmListener and the background start in internal/gatecli/pair.go, the SSH start in internal/gatecli/farmssh.go) stop working if the verb refuses such a start?"
  - "internal/farmlisten/socket.go#peerRefusal and strandbroker's Placer.Worktree: can a placement that hangs on a tmux call hold a client's connection or the listener's shutdown after the caller has left or the listener is stopping?"
  - "internal/farmlisten/socket.go#peerRefusal and the PeerWorktree doc in internal/farmlisten/run.go#Options: does every refusal of a tented call name a way forward, does the doc promise no more than Placer.Worktree's errors deliver, and can an empty placed worktree pass the comparison with the lease's worktree?"
  - "pattern/PATTERN-gate-farm.md, section Tented gate calls: does each clause name what holds it, and does a named test hold what it is credited with (TestSocket_TentedPeer stubs PeerWorktree)?"
---

The first entry is the open gating question.
The others cover the smaller points still open from round 1, at the sites a fix would change.
