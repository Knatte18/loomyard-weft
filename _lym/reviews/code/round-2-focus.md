---
round: 2
focus:
  - "Every path that writes a task on recipe motif, against the refusal in internal/boardengine/motifreason.go for a bug or enhancement entry with no motif_reason: does the recurring filing in internal/boardengine/recur.go#recurringTaskFields carry the reason, and can a write that changes labels in internal/boardengine/triageguard.go#judgeTriageCreate avoid the refusal? Check that each test row in internal/boardengine/triageguard_test.go checks what its name says."
  - "Who may set, change or clear motif_reason: compare internal/boardengine/motifreason.go and internal/boardengine/intakeguard.go#judgeIntakeAdd with what the comments in task.go and doc.go say about run agents."
  - "Every message that offers a way forward to a motif task (the refusal in internal/boardengine/motifreason.go, storedRecordStartRefusal and raddleStartRefusal in internal/battencli/startguard.go, noStoredRecordStartRefusal in internal/loomcli/sharedbootstrap.go): can the reader it addresses run the step it names, for a bug or enhancement task too?"
  - "Every text an agent or reader gets on recipe, profile and triage writes (triageAgentWrites in internal/dobbyengine/triageagent.go, contracts/specs/beam-triage-spec.md, docs/overview.md, internal/dobbyengine/doc.go, plugins/ly/skills/board/SKILL.md, the profiles Long text in internal/boardcli/picklists.go): does it agree with what `lym board entry-types` prints and with the writes the board's guards allow that reader, and does it restate the rule set?"
  - "Lists that should hold the new verb or field: lymReadOnlyAllowed in internal/shellguard/readonly.go, the carrier list in pattern/PATTERN-heddle-instructions.md, and the comment of scopeChanged in internal/boardengine/runlock.go."
---

The entries name the places where the new rule set and the new refusal meet other code and text.
