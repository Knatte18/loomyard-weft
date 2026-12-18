---
round: 1
focus:
  - "`operatorStepLine` in `internal/dobbyengine/autonomyfold.go`: check each claim in the new text against what `internal/relayengine/held.go` and `usernote.go` do (which halts get a hold, which get a user note, the cases where no note is filed or filed later, what the note body names, at which autonomy levels), and settle whether the line promises an operator anything the code does not do."
  - "Same line: settle whether a reader can tell which commands close the note, lift the hold and resume the run, and whether the sentence agrees with the other descriptions of this behaviour (`contracts/orchrole/orch-role.md`, the knock-off text in `internal/dobbyengine/chaseline.go` and its doc.go entry)."
  - "Scope against the Goal in the decision record: settle whether the reconcile notice is the only text that still names just the hold and the Slack post on an operator-only step, or whether a doc, comment, test or other notice needs the same change."
---

The diff is one commit that extends one notice constant.
The answer key is the Goal section of the decision record; its other sections are empty.
