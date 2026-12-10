---
round: 2
ledger:
  - key: hook-delivered-pointer-tests-drop-skills
    rounds: [1]
    status: resolved
  - key: skill-load-reply-text-unchecked
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: stencil-comments-skills-before-pointer
    rounds: [1]
    status: resolved
---

Round 1 raised three findings: a gating design one (the hook-delivered-pointer tests dropped `withSkills`), a decision one (the load-turn reply text goes unchecked), and a consistency one (the stencil comments said the skills always load before the pointer).

Round 2's fresh review confirmed the test fix: both tests run the skills turn before the pointer step, and they fail on every way `hookDelivered` can break. It also confirmed the stencil comments now agree with doc.go. Both of those keys are resolved.

skill-load-reply-text-unchecked stays open at decision/LOW. Rulings arbiter-r1-e5befa and parent-61f304 accept the shared ClassifySkillLoad check. The finding is held open only so the parent can close it formally, and it does not gate. It is marked design-wrong because either way the parent closes it changes the agreed contract, not a local line.

Side note from the review: `_lym/landing/summary.md:42` is stale. It still says the tests drop their skill list.
