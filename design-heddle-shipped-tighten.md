# The heddle text lym ships says each rule in as few words as it needs

`heddle-shipped-tighten` · Task · enhancement, heddle, docs · starting · Worktree-Create

## Seen (operator, 2026-12-06)

The heddle text lym ships says short things at length.
`lym-board-policy` (`internal/heddleengine/board-policy.md`) is the worst: long, with much text per rule.
The glossary (`internal/heddleengine/glossary.md`, `glossary-core.md`) and the short shipped entries
(`lym-batching`, `lym-plan-edits-before-gate`, `lym-shell-directory`, `lym-notebooks`) carry the same habit.

## Decision (operator, 2026-12-06)

- Rewrite each shipped heddle text so it states every rule it holds now, in as few words as the rule needs.
- Board-policy first and hardest: cut repeated rules, restated reasons and examples a rule does not need,
  and merge rules that say the same thing in two places.
- No rule changes meaning, and none is added or dropped; only the wording shrinks.
  Where two rules contradict each other, keep the text as it is and name the pair in the change description.
- The change description gives each file's size before and after.
- Tests that pin a phrase of these texts follow the new wording.
