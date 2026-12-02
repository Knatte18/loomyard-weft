---
round: 1
focus:
  - "internal/heddleengine/render.go, target.go, shipped.go: does the skill target render frontmatter first, then the heddle marker, then lym's shipped entry, then repository entries, so a hub rule wins where the two differ?"
  - "internal/heddleengine/shipped.go and board-policy.md: the shipped board-policy entry's text against the removed plugin skill's rules; does the move drop, weaken or alter any rule the answer key did not ask to change?"
  - "The motif rule from the board entry (propose a motif only for three or more tasks or an open design; otherwise darn, `solid` when it needs more review): does the diff land it as the first repository entry, or does it leave it unlanded?"
  - "internal/agentconfig/reinterpret.go, internal/fabricengine/reinterpret.go, internal/reedengine/reinterpret.go: do the reinterpretations rename ly:board-policy and extend the warp exclude list correctly for hubs with their own lists, idempotently, with failure paths handled?"
  - "internal/shuttleengine/codexengine/skillload.go: does a skill named with no plugin resolve from the anchor's .claude/skills/<name>/SKILL.md for both engines, and are missing-file and error paths handled?"
  - "Removal of the ly plugin's board-policy skill (plugins/ly/skills/INDEX.md and the skill file): is any reference to ly:board-policy left in code, templates, contracts or docs?"
  - "Scope: does the diff change anything the board entry does not license, and are docs/overview.md, doc.go files and pattern/PATTERN-heddle-instructions.md consistent with the change, with no repository document naming the tooling that wrote it?"
  - "Tests: the new reinterpret_test.go and render tests against the test-economy rules; flag duplicates, tautologies and per-helper tests only with the covering test named."
---

Seed focus from the committed range's stat and the board entry. The decision record holds only the board entry under `## Goal`, so the entry is the measuring stick.
