---
round: 1
focus:
  - "Scope against the amended entry: it asks for a way forward that never deletes a friction note, names keeping the note and restores only non-friction paths. The diff also makes accept-audit clear a changed friction note. Settle whether that behavior is licensed and whether every rendering of the way forward says what the entry asks."
  - "Every caller of splitRecordsSidePaths and pendingPathsWayForward (internal/websterengine): does dropping a changed friction path agree across accept-audit, the pending way forward, run-entry refusal and any other refusal text, including a finding whose paths mix friction notes with other records-side or tracked paths, or are all friction notes?"
  - "isFrictionNote and recordsSideStatus: what is kept for a deleted friction note, the friction directory itself, a nested or non-note file under it, a symlinked path, or a missing MasterRecordsBase? Do the note text, the doc comments and the change description hold for each case?"
  - "Geometry.FrictionDir: is it set on every production path that builds a hub Geometry used by the audit, and does it resolve to the directory the sessions write their friction notes in, including a hub whose anchor is a subdirectory?"
  - "Test coverage in TestAcceptPendingAudit_RecordsSidePath: do the rows pin that the way forward names no rm or restore for a friction note, and is the mixed friction and non-friction case covered?"
  - "The accept-audit help text in internal/webstercli/acceptaudit.go drops wording unrelated to friction notes: is any information a caller needs lost, and do the help text and the docs for this behavior (internal/websterengine/doc.go, any spec or stencil describing accept-audit) agree with the code?"
  - "Commit messages and change description: check the rubric's Root-Cause trailer requirement for a bug fix, the claims about the origin of the reported finding, and the Merge danger door and blast radius."
---

Seed focus from the decision record, the range diff, the commit log and the change description.
