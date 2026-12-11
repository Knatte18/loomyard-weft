---
round: 1
focus:
  - "internal/boardengine/board.go, runlock.go and taskguard.go: which sessions does isOperatorOrOrchSession admit (empty name, orch roles, unparseable names, any orch of any beam or hub), and does that match the Goal's 'the operator, or an orch on the operator's word'? Compare with the other writer checks (IsRunAgentSession, the decision verbs' orch chain) and check every board write path that can change a beam project's body, including the web viewer's."
  - "internal/boardengine/replay.go: is replayCorrectsBody sound? Settle whether every replayed change was judged by a local write that knew its writer, whether removeEntry needs the permission at all, and whether a test covers a replayed body correction."
  - "internal/boardengine/decision.go bodyEditRecordWarning and siblings.go: does the new warning fire on exactly the writes that correct a held project body, on every path that reports warnings (upsert, promote, merge, board server)? Are the doc comments, including UpsertResult.RecordWarning's 'ways to carry the edit into the record', true for the new case?"
  - "Wording that states who may edit a running project's body or what the record binds (docs/overview.md, boardengine/doc.go, the refusal text, CLI help, stencils and plugin skills): does any place still say the body takes no edit, or disagree with the new rule? Does the refusal's way forward work for the session that receives it?"
  - "internal/boardengine/runlock_test.go: do the changed and added rows still check what their names say, and are the added helpers (runAgent, upsertBodyWarning) placed so that each doc comment still sits on its own declaration?"
---

Seed focus for round 1, drawn from the diff of commit 264a65389 against the decision record.
The record holds only the Goal; its other sections are empty.
