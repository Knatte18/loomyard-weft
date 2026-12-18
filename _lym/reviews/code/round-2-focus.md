---
round: 2
focus:
  - "lymnet/peerengine/login.go LoginScript and the farm server's release store (lymnet/farmserve/release.go running(), Hello.ReleaseRunning): settle whether a release's plugin tar is bound to the signed manifest's plugin_tree_hash before the farm treats it as installed or offers its plugin to callers, as lymnet/farmserve/push.go incomingRelease.checkPlugin does for the link push, and whether a test covers a tar that differs from its manifest."
  - "lymnet/farmlisten/deploy.go runDeploy installOn error branch: settle what state the farm is left in when the login fails after it ended the running server, whether a start, check and swap back follow, and whether a transient install error demotes the peer to link pushes for the listener's life."
  - "lymnet/farmlisten/deploy.go runDeploy and resumeDeploy: settle whether a listener that ends or dies while the remote login still completes leaves an installed release that a later listener checks and, on failure, swaps back, given that pending.json is written only after installOn returns."
  - "Docs and patterns that describe the farm user's forced command (pattern/PATTERN-gate-farm.md forced-command logins clause, lymnet/farmserve/doc.go, docs/gate-farm.md deploy steps, PATTERN-lym-release deploy clause): settle whether each agrees with the code, where the root-owned login serves release-install and hands every other word to lym farm entry."
---

Focus targets the gating design areas and the affected-set consistency of the round-1 diff.
