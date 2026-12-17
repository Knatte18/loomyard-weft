---
round: 1
focus:
  - "internal/boardengine/motifreason.go and board.go: does every write path that can leave a bug or enhancement task on motif go through the check (upsert, upsert-batch, promote, merge, set-status, intake, raddle, recurring filing, replay, the board-default recipe), and is the before/after comparison by slug right across rename, merge and label or kind changes?"
  - "The rule that no run agent may give a motif_reason: check what IsRunAgentSession covers against the sessions that write the board (triage agent, intake, board-tidy, describer, run strands), whether a reason can arrive or change by another route, and whether the board stores and shows it wherever a reader needs it."
  - "contracts/specs/beam-triage-spec.md against the three texts it replaces (role-triage.md, autonomy-kind-triage.md, beam-template-triage-agent.md): was any rule dropped, widened or reassigned between the orch and the triage agent, and do its statements agree with the agent's writes and refusals, the autonomy rows and the entry-type rule set?"
  - "The one-source requirement: search stencils, orchrole files, skills, heddle layers, autonomy rows, CLI help and Go-filled prompt text for a remaining restatement or contradiction of the type, recipe, profile or bundling rules, and check that each reader the record names (orch, board sessions, triage agent, raddle, intake, autonomy module, run agents) reaches the set."
  - "board-policy.md and placement-rules.md: did the removed Recipes and Profiles text carry any rule that board-entry-types-spec.md now omits or words differently, including what becomes of a feature, research, sketch, user or hub-added type?"
  - "internal/specverb, lym board entry-types and lym beam triage-rules: can every reader the texts send there actually run the verb (triage agent session, run agents, tented worktrees, an existing hub whose specs directory lacks the new files), and do help, docs and failure messages match the behavior?"
  - "The changed tests and commit messages: do the altered board and triage-guard tests still check what their names and comments say, is each new behavior covered where it can break, and do the Root-Cause line and the added shared triage instruction stand against the decision record's scope?"
---

Seed focus for round 1. The diff was read only to choose where to look; nothing here is a finding or a verdict.
The decision record has a goal section only, with no plan, so scope is judged against that goal.
