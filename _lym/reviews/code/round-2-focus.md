---
round: 2
focus:
  - "D6 says \"A peer's run never reaches the serving user's keys, logins or repositories\". In own-user mode, check every place where the server reads, writes, lists or changes the owner of something a run has written or can still change, outside what runIdentity.act covers: layOutTree and its InitEmpty call in internal/farmserve/runsession.go, keepBuiltTree, copyTree and copyFile in internal/farmserve/buildstore.go, and runDir.empty, handOver, ownTree and makeWorkDirs around internal/farmserve/peerroot.go. Settle whether a symlink, a .git file or directory, or a directory handle passed between two runs of one peer can lead that work to a file of the operator's."
  - "Two runs of one peer share its caches, and a run directory is reused by a lease's next run while a kept build outlives its run. Settle what an earlier or a concurrent run of the peer can still reach or alter in a later run's directory or in a kept build."
  - "In internal/farmserve/ownuser_linux.go, check EnterOwnUser on both a first start and a re-exec after a release against PATTERN-child-processes, and check whether MountOwnUser yields a fresh RAM root at /srv/lf on a host that already has a tmpfs there."
  - "In own-user mode, follow the refusal paths to see whether each one can be cleared and names a way forward that clears it: installRelease and refusedHere in internal/farmserve/ownrelease.go, storeRunningRelease in internal/farmserve/push.go, and takeOwn in internal/farmserve/release.go."
  - "In internal/farmserve/ramroot.go, check how peers and makePeer behave when one peer's directory has no usable subordinate id or was left by a server that died between making it and giving it away, and what that does to the other peers' cache trim and to that peer's grants."
---

The entries point at the areas where round 1 found gating defects, so that a fresh review judges the code as it stands after any fix.
