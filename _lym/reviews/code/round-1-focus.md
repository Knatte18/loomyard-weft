---
round: 1
focus:
  - "Text that describes a run's reflection, both inside and outside the changed files: for each, settle whether this diff makes it false and whether it falls to this part. Places to start are contracts/stencils/shed/shed-template-driver.md (near line 188), docs/overview.md (the selfreport line near 713, the friction-notes lines near 1675, the envelope line near 1993), internal/preflight/preflight.go (header), internal/friction/doc.go, internal/battenshed/doc.go and landfriction.go, internal/loomengine/template.yaml (loom.friction keys) with FrictionConfig and internal/battencli/keynames.go, and the lym loom help text in internal/loomcli/cli.go."
  - "pattern/PATTERN-run-records.md, Friction capture: the record's Constraints give new wording for this rule's background, and the diff does not touch the file. Settle whether that rewording belongs to this part (D1) or to a later part of the design."
  - "The record's acceptance item 'a board note asks to drop the stub Friction-Reflect row': settle whether the note exists and says when the row may be dropped."
  - "Deleted tests in internal/frictionengine (reflect_test.go, reflect_unix_test.go) and the new spec_test.go: settle whether every case that covered the kept buildReflectionSpec, RenderReflectionPrompt and renderNoteList still has a test, including the engine choice and the parent directive. Settle too whether seam_enforcement_test.go still checks what it says."
  - "Kept code in internal/frictionengine (Deps fields, the Shuttle interface with Run and Attach, the status constants, their comments): settle which of it the kept functions or another caller still read, given the record removes the Deps only Reflect and archiveCovered read."
  - "cmd/lym/testonlycode_linux_test.go: the diff removes a comment sentence about farm parts and adds three allowlist entries naming part dobby-friction-reflection. Settle whether the removal is justified by the remaining entries and whether the named part exists."
  - "internal/loomcli test removals (friction_test.go, halt_test.go) and the other fixture edits (shedrecipe, envkit, battencli wire_seams_test.go, preflight integration test, loomrecipe shape_test.go): settle whether any removed assertion covered behaviour that survives, such as halt-note writing and the envelope's friction key."
  - "Acceptance test internal/loomrecipe/frictionreflect_test.go: settle whether it covers every recipe and status case the record's acceptance criteria and D1 need, and whether the sibling tests in that file still match their names and comments now that the row is a stub."
---

Seed focus for round 1, taken from the decision record, the two commits and a search for reflection wording.
