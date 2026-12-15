---
round: 1
focus:
  - "internal/orchengine/watcher_replies.go and state.go: does a refused defer reach the orch as a mail in every cycle kind (hard and requested), and is a defer that is allowed still handled as before?"
  - "internal/orchengine/watcher.go, prompt.go and state.go: a watcher mail during the note phase starts another turn; does the note gate still pass and does the following /clear or /compact still run exactly once, with no loop or lost cycle?"
  - "contracts/stencils/orch/orch-template-defer-refused.md, stencils.go and contracts/orchrole/orch-role.md: does the stencil wording and the role text match what the watcher actually does, and is the stencil registered like its siblings?"
  - "internal/orchengine/watcher_replies_test.go, fakecreel_test.go and watcher_test.go: do the tests exercise the refused-defer path and the note-phase interplay, and do the edited existing tests still check what they say?"
  - "internal/orchengine/watcher.go split into watcher_replies.go and the cmd/lym/filelength_test.go change: was the move behavior-preserving, and was the length limit loosened rather than the code kept within it?"
---

Seed focus for round 1. The decision record holds only a goal, with no rulings.
