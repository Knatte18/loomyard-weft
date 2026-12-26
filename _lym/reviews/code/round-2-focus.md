---
round: 2
focus:
  - "internal/boardengine/dossier.go#checkDossierLabel, its caller validateLabels in internal/boardengine/labels.go and the table in internal/boardengine/labels_test.go: can any board write, including one that replaces the kind and labels of an existing dossier, turn a dossier into a task or a project, and does the refusal text stay true for every case it covers?"
  - "internal/battencli/startguard.go#readStoredRecordStartRefusal and Board.ClaimRunStart: what happens on `lym batten run` of a dossier slug that has no batten status file, and do the docstrings of the guard match it?"
  - "internal/loomcli/darnwiring.go#wireDarn, gateslot.ProseOnly and resolveRedFirstGate in internal/shedrecipe/entries_gate.go: on a groundwork run of an entry labelled bug, do the writer prompt and the gates ask for the same thing, and does any run that does land a fix lose its red-first check?"
  - "Text that describes a run ending as a dossier: the stop steps in contracts/stencils/darn/darn-template-write.md and darn-fragment-measurements.md, the land_notice and orch_wake_batched comments in internal/dobbyengine/template.yaml, internal/dobbyengine/config.go and internal/beamsetting/beamsetting.go, the `# Dossier` section of internal/boardengine/doc.go, the refusal way forward in internal/loomshed/dossierfile.go, and the bench-pair docstrings in internal/fabriccli/roleguard.go: does each agree with what the code does?"
---

The entries name the sites where a change to this diff would need a fresh read.
