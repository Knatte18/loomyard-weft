---
round: 1
focus:
  - "internal/autonomyengine/release.go planReleases: for a task in the bundled-fixes project released on its own, settle whether the project's own state (park, depends_on, status, beam ownership) still gates the release as it should, and what the pre-change exception for this project did."
  - "internal/autonomyengine/release.go: settle whether the depends_on and cycle handling (module-label edges, a project waiting on its member tasks) stays correct when members of one project are released one by one, across ticks and within one plan."
  - "boardengine config: settle how the new board.yaml key behaves in a hub whose board.yaml lacks it, and in a binary that does not know it once a hub sets it; check the change description's Merge danger door and blast radius against that."
  - "contracts/orchrole/role-triage.md and contracts/stencils/beam/beam-template-triage-agent.md: settle whether the new wording works when the key is empty, whether the named command prints the key, and whether any rule the old text carried is dropped."
  - "Other statements of the release-through-project rule (docs, specs, stencils, doc comments, board code): settle whether any now contradicts the exception."
---
Seed focus for round 1.
No round has been judged yet.
