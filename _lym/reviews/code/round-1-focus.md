---
round: 1
focus:
  - "internal/haltnote/haltnote.go, the const block, Row, Render and parseRow: do all comments that describe a history row's field order and positions still hold now that a row can carry a repeat field before its route?"
  - "internal/haltnote/haltnote.go parseRow: it moved from a four-part SplitN to Split with prefix matching on each trailing field. Settle how it behaves on notes written by older binaries, on a field it does not know, on a route value that contains the row separator, and on a malformed repeats field, against Parse's documented tolerance."
  - "internal/haltnote/haltnote_test.go and internal/loomcli/halt_test.go: do the added cases check the Render to Parse round trip of Repeats and LastAt, and does each fixture describe a row that appendOrFold and foldsInto in internal/shedengine/run.go can produce?"
  - "Scope against the Goal in the decision record: trace every other writer of status history rows into a note or report (for example writeHistoryRows in internal/loomcli, used by the crash-resume note) and every reader of haltnote.Row, and settle whether any of them is a case of the same defect that the change missed."
  - "Commit f9051d910: check the subject, body and Root-Cause trailer against the code, and check the changed lines, including the composite literal in internal/loomcli/halt.go and the added comments, against the repository's own rules and comment conventions."
---

Seed pass: no round has been judged yet.
The diff is one commit over four files in `internal/haltnote` and `internal/loomcli`, and the run has no plan, so the decision record's Goal is the answer key.
