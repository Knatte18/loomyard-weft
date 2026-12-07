---
round: 2
focus:
  - "internal/gatecli/redfirstcheckout.go#buildInWorktree: does the build of gate.build in the worktree hold an internal/gateslot slot as pattern/PATTERN-gate-slot.md requires, released on every exit path, with no deadlock against a slot its caller already holds, and is it listed among the non-tier holders in internal/gateslot/doc.go?"
  - "internal/gatecli/redfirstcheckout.go#buildInWorktree: does the build get the same child environment as the gate's own build (gateEnv with the hub env module's entries, in internal/gatecli/run.go), and how are a timeout, a cancellation and a shell that did not start reported?"
---
