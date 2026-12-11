---
round: 1
focus:
  - "internal/boardengine/board.go, the RenderToDisk branch: trace every caller of boardCriticalSection and boardCriticalSectionRollingBack, including Rerender, init-like paths and RewriteEntrySettings. Settle whether each still behaves correctly when a render failure no longer returns an error, in particular any caller whose purpose is the render itself."
  - "internal/boardengine/board.go, the new logger.Warn: the answer key asks for the saved write's result with a render warning. Settle whether the warning reaches the caller of `lym board` (CLI output, JSON `warning` key, non-CLI callers) as the key means it."
  - "internal/boardengine/board.go, the steps after a failed render (event record, sync and background push, DecisionRecordError return, the rollback closure): settle what partially written board files do to them, and whether comments and doc.go still describe the failure and rollback behaviour accurately."
  - "internal/boardengine/sketch.go, checkRaddleWaits: walk every write path that can leave an open raddle task with a depends_on slug (promote, set-deps, upsert, merge, rename of the task or of its dependency, reopen, recipe change, import or filing of parts). Settle whether each is refused or allowed as intended, whether any legitimate write is refused for a wait the task already held, and whether the refusal's way forward works from each path."
  - "internal/boardengine/sketch_test.go and board_test.go: settle whether the reworked cases still check what their names and the TestDiscussedPromotion comment say, and which refused or allowed paths of the new rule have no test."
  - "contracts/orchrole/orch-role.md, contracts/stencils/autonomy/autonomy-kind-notice.md, plugins/ly/skills/board/SKILL.md and internal/boardcli/cli.go: settle whether they agree with each other and with the answer key on whether and when a Sketch's promotion waits, and whether any other text in the repository (help strings, stencils, skills, doc comments) still tells an agent to give a Sketch or raddle task a depends_on."
  - "contracts/stencils/autonomy/autonomy-kind-notice.md: settle whether the remaining text, including its opening reference to the cases below, still reads correctly after the removal and meets the stencil wording rules."
---

Seed focus for round 1, drawn from the diff `bbd12c5724c875a742acdaf1b367f25c4fa496cc..HEAD` (two commits) and the decision record's two goals.
The record's Scope, Decisions and Acceptance criteria sections are empty, so the Goal section is the answer key.
Nothing here is a verdict.
