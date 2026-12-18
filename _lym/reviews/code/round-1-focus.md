---
round: 1
focus:
  - "internal/beamcli/rootdrive.go: does the verb stop the beam's dobby and orch, clear the owner and set the root-driven mark in an order that leaves a consistent state if a step fails partway, and does it leave in-flight runs untouched as the record's Work list requires?"
  - "internal/beamcli/rootdrive.go: are both refusals present (machine that does not own the beam, beam already root-driven), and does each message name the way forward?"
  - "internal/boardengine/ownerplan.go and ownerset.go: does the new owner-clearing code mirror how adopt sets the owner, and is the root-driven mark written the same way the rest of the repository reads it?"
  - "internal/orchcli/stop.go: what changed and why, and does the change alter behaviour for existing callers of orch stop?"
  - "internal/beamcli/rootdrive_integration_test.go: does the single test take a self-driven beam with a released task to root-driven and show the dobby above it starting that task, or does it only check state flags?"
  - "Docs (README.md, docs/overview.md, beamcli/doc.go, boardengine/doc.go, heddleengine/glossary.md): is every place that says only lym adopt changes how a beam is driven updated, and do comments follow the repository's comment convention?"
---

Seed focus drawn from the diff stat and the decision record's Work and Tests sections.
