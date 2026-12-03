---
round: 1
focus:
  - "internal/battencli/catchup.go: does the detached-HEAD check apply only to a hand-made detach, with the detach marker case still pushed or handled as before, and does a run that is detached still let the rest of the hub's runs push and the catch-up succeed?"
  - "internal/dobbyengine/catchup.go, catchupwait.go, loop.go: is the detached list carried from the catch-up result to the notice, is the notice posted once per run while the catch-up keeps listing it, and is the per-run record cleared when the run's branch is checked out again so a later detach is reported anew?"
  - "internal/dobbyengine: does a detached run's push really wait and resume once its branch is back, with no scheduling step held in between, and is the catch-up still owed for a genuine push failure?"
  - "Tests (catchup_integration_test.go, catchup_test.go, loop_catchup_test.go): does each test check the behaviour its name states, and does the diff duplicate coverage between the integration test and the engine tests (Test economy)?"
  - "Stencils and contracts/orchrole/orch-role.md: do the added lines forbid detaching the task worktree for a before measurement and name a separate checkout, without dropping or weakening an existing rule in the same stencil (Stencil wording), and does repository prose avoid naming the tooling that wrote the change?"
  - "Commit b2689a193 trailer Root-Cause: does it name the defect the diff's fix removes? Also check internal/dobbyengine/doc.go against the new behaviour."
---

Seed focus for round 1. The answer key is the board entry alone: skip a run whose code worktree is detached, report it once, keep scheduling, push later; and make the planning and granting instructions forbid detaching HEAD for a before measurement.
