---
round: 1
focus:
  - "internal/orchengine/watcher.go typeReloadStep / settleSkillTurn: does the skills step after a compaction send the same one-turn SkillLoadMessage (internal/shuttleengine/claudeengine/skillload.go) and verify it as internal/shuttleengine/loadturn.go does, meaning each skill loaded and the reply `ok` then the skill names in order, as the goal requires? Or does commandLoadSkills only resemble it?"
  - "Goal coverage across entry points: do `lym orch distill` (compact-cycle request), `lym orch refresh` (clear-cycle request), a watcher-started cycle, a self-started auto-compaction and an operator-typed `/compact` all reach startReload with the skills step now? The doc.go line claiming a typed `/compact` writes the same boundary and is reloaded the same way has no test in the diff. Is that claim backed?"
  - "Skill-list source: the watcher gets c.orchSkills from agentConfig Agents.Skills(RoleOrch) in internal/orchcli/cli.go. Is that exactly the list the orch's launch loads, with no second list?"
  - "watcher_test.go and watcher_compact_test.go hook-delivered-pointer tests: the diff drops e.withSkills(), so the session-start-hook delivery path is no longer tested with a skills step ahead of the pointer. Do these tests still check what their names say? Is the hook-delivered pointer plus the skills step now inserted before it (mark date versus PointerMarkSince, skills loaded after the pointer was already delivered) correct and covered?"
  - "Removing State.ReloadSkipsSkills (json reload_skips_skills): is a persisted state from an older binary that was mid-reload with the flag set handled safely on upgrade, so it does not mis-step or stall?"
  - "Root-Cause trailer and commit message: they claim the session 'did not follow' its skills after compaction. Check that the message, the doc.go reload-sequence text and the orch-role.md / orch-template-reload.md stencil comments agree with each other and with the code, and that the comment conventions hold."
---

Seed rationale: the diff is a single commit that removes the compaction-only skip of the reload's skills step.
The main risks are whether the reused step really is the verified SkillLoadMessage turn the goal names,
whether every compaction entry point named in the goal now reaches that step,
and whether the test edits that drop `withSkills()` quietly narrowed coverage of the hook-delivered pointer path.
