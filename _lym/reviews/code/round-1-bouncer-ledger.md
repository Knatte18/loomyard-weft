---
round: 1
ledger:
  - key: hook-delivered-pointer-tests-drop-skills
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: skill-load-reply-text-unchecked
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: stencil-comments-skills-before-pointer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (first round): three findings, one gating.

- hook-delivered-pointer-tests-drop-skills (F1): TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped and TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped lost withSkills(), so the production order (hook writes mark → plugins → skills turn → pointer step checks mark) is untested. The fix restores withSkills(), ends the skills turn, and asserts the skills call; a local test correction, so mechanical.
- skill-load-reply-text-unchecked (F2): the goal names a reply check (`ok` plus skill names in order) that the shared ClassifySkillLoad never performs, for any agent. A parent decision: accept the shared check or file new work. Marked design-wrong since either outcome changes the agreed contract.
- stencil-comments-skills-before-pointer (F3): header comments in contracts/orchrole/orch-role.md:13 and contracts/stencils/orch/orch-template-reload.md:3 say skills always load before the pointer, which the hook path contradicts; the review gives exact replacement text.
