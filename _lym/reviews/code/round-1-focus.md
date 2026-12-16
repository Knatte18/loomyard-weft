---
round: 1
focus:
  - "internal/tendercli/cli.go refuseCaller: the sandbox error message begins with `pause:` yet the function serves pause, resume and revive; settle whether the wording fits all three verbs and matches how neighbouring refusals name the verb."
  - "internal/tendercli/cli.go refuseCallerIn: settle that sandboxhub.RunMayWrite(strandName, location.HubPath) keeps the caller's own hub at its own pair only (own hub never permitted) and that an orch or external caller, or an agent acting on its own pair, never reaches the sandbox lookup."
  - "internal/tendercli/cli.go: settle whether a whole-hub call (empty slug) from a run session is permitted on a listed sandbox hub, as the Goal states, and whether every pause, resume and revive call site passes through refuseCallerIn."
  - "internal/tendercli/cli_test.go: settle that the new tests cover permitted sandbox, unlisted hub, own hub, lookup-error and whole-hub cases, and that each asserts what its name says without loosening the existing refuseCaller cases."
  - "docs/overview.md, internal/tendercli/doc.go, internal/creelconfig/doc.go, internal/creelconfig/template.yaml, internal/sandboxhub/sandboxhub.go: settle that every doc and comment naming what the sandbox permit covers agrees with the code, and that no other description of the permit still lists only config writes and task creation."
---

Seed pass: focus drawn from the committed diff against the Goal in the decision record, which has no Scope, Decisions or Rulings sections yet.
