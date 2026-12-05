---
round: 1
focus:
  - "internal/areaengine/session.go and restrict_linux.go: does the narrowed ruleset replace only the hub-wide grant and keep every other grant the area holds (account directory, toolchains, caches, /proc)? Does Narrow fail closed when the nested domain cannot be applied?"
  - "internal/areaengine/session.go: which roles narrow and which do not (orchestrator, driver, tackler, piecer). Is the exemption list consistent with how those roles act across the hub or start panes, and does any other role still need a folder the pair grant omits?"
  - "internal/areacli/session.go: does the verb run the provider line unchanged outside an area, wait on its child, and pass its exit status and signals through? Check the failure paths: missing strand name, supervisor unreachable, ruleset refused."
  - "internal/shuttleengine/areasession.go with open.go, relaunch.go, accountrelaunch.go and run.go: does every launch path wrap its provider line when, and only when, the spawning process runs inside an area? Is quoting of the wrapped line safe?"
  - "internal/areaengine/client.go, protocol.go, supervisor.go and hostexits.go: does the new rules verb leak anything to a process outside the area, and does the hostexits change keep its old behaviour?"
  - "Test economy in the new session_test.go, restrict_linux_test.go and areacli/session_test.go: duplicated coverage, tautological expected values, per-helper tests the public surface already covers."
  - "PATTERN.md, docs/overview.md and the probe study: do the changes land the closed-area entry's session narrowing, and does any document name the tooling that wrote the change?"
---

Seed focus from the decision record's Goal, the only artifact, and the commit messages of the range.
The record's other sections are empty, so scope is judged against the Goal's Decision and Design paragraphs.
