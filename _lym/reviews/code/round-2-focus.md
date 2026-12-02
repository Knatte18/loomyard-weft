---
round: 2
focus:
  - "internal/farmserve/serve.go `serveHeld` and internal/farmserve/restart_linux.go: after a swap's `syscall.Exec` and after a rollback re-exec, does the new image call `proc.ReapInheritedChildren` before it starts any child, as PATTERN-child-processes requires of a self re-exec'ing process?"
  - "internal/farmserve/provision.go `provision`, `holdProvisions`, `releaseProvisions` and connection.go `finishProvision`: when a Provision arrives during a swap's hold and the swap's probe then fails, is the caller left down for its connection, and is the Go stream's staging directory removed on every early return?"
  - "internal/farmserve/update.go `swap`, `connected` and `restorePrevious`, with the start script in internal/gatecli/pair.go: when the server runs as `lymfarm.previous`, does a swap leave a server binary in the install directory after the first connection removes the previous path?"
  - "internal/farmserve/serve.go, handoff.go and update.go `forgetRefusedUpdate`: does any path lift a refused build before the caller's build changes, and does the way forward of each refusal that names a restart stay true?"
  - "internal/farmserve/update_test.go and provision tests: does a test drive each branch the diff adds in `receive`, `add`, `begin` and the provisions hold, and does each assert a literal expected outcome rather than one computed by the code under test?"
---

Round 1 left gating design findings, so the next round reviews the fixes with the same lenses.
