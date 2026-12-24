---
round: 1
focus:
  - "lymnet/farmserve/serverkeeper.go, serversteps.go and farmhold.go, with their peer-service callers: does the farm's own peer service start, keep and stop the server as D7 says, in own-user and farm-user mode, including across a role change, a service restart and concurrent start or release calls?"
  - "Release path (farmserve/release.go, serversteps.go, farmlisten/release.go and update.go): is release-install used only when no server runs or a run-free server has neither taken nor refused within the bound, is a waiting or refusing server never stopped, and does release-install run no lym in the login?"
  - "Failed release record (peerengine/failedrelease.go, peerservice/release.go, peercli/list.go and start.go): is the serial recorded and never put in again, does list name the release, its cause and both ways forward, does peer start lift it, and can a transient or unrelated failure record a release as failed or a real failure go unrecorded?"
  - "Loopback login and policy (peerengine/farmlogin.go, login.go, ssh.go, sshwords.go, policy.go, setup.go): does the farm key admit loopback only and give no lease, is no other machine's key left able to reach the farm user (old key lines included), and does the server take its release key only from its own machine?"
  - "Lease check (farmserve/scheduler.go, peers.go, peerruns.go, farmcore/peers.go): does it read the role and each sender's hubs from the policy, and what happens with a missing, stale or unreadable policy?"
  - "peerservice/drain.go: on another installed build, does the service refuse new runs, wait for every relayed run, close farm connections and restart, without a race that admits a run, a wait that never ends or a restart loop?"
  - "D14 across the whole tree, not only changed files: does any message, note, way forward, template, doc, creel text or tools/deploy line still name a removed verb or flag, or describe sender deploy and swap back?"
  - "Removed code (farmssh.go, pair.go, farmlisten/deploy.go, repin.go, farmdeploy.go, farmlacking.go) and removed or shrunk tests: did a still-needed behaviour, check or test case go with them, was any surviving assertion loosened, and is anything left without a reader?"
  - "D15 and the two additions of 2026-12-24: the three move steps and closing swap check in docs/gate-farm.md, the script named as lacking for an earlier farm-user lym, AllowTcpForwarding no, the dropped boot line, value and BootIDFile, the raised PeerSetupRevision and the ssh -R note."
  - "New and changed comments, package docs, pattern files and commit messages: do they agree with what the code now does and follow the repository's conventions?"
---

Seed for round 1. It rests on the decision record, the commit list and the diff stat; no diff hunk was read.
