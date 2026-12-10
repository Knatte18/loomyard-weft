---
round: 2
focus:
  - "In internal/orchengine/watcher_test.go (TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped) and internal/orchengine/watcher_compact_test.go (TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped): does each test run with a non-empty orch skill list and drive the production order after a compaction, where the session-start hook writes the resume mark, then the plugins step, the skills turn and settleSkillTurn run, and only then typeReloadStep calls hookDelivered? Settle whether each test would fail if the hookDelivered mark comparison broke."
  - "In contracts/orchrole/orch-role.md (header comment near line 13) and contracts/stencils/orch/orch-template-reload.md (near line 3): do the comments about when the orch's skills load agree with internal/orchengine/doc.go's reload-sequence section, given that after a compaction the session-start hook (ResumeContext) can deliver the pointer before the skills turn runs?"
---

Both entries name sites where round 1 left open questions about the change to run the skills step on every compaction reload; the reply-text question is a parent decision and is not a review focus.
