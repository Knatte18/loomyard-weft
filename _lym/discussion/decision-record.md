## Goal

```markdown
## Seen

On 2026-11-30 an orch on OSL-1046 set `recipe: tapestry` on tasks, which is too expensive, because `plugins/ly/skills/board-policy/SKILL.md` says:

- "Every task runs through loom, bug fixes included. Never set `recipe: darn` on a board entry yourself; a task runs darn only when the operator names darn for that task."
- "Never propose one note alone as a loom task ... propose darn for a small change and let the operator name darn."

That text predates darn as the default recipe.
`plugins/ly/skills/board/SKILL.md` says an empty `recipe` means the hub's `default_recipe`, which is `darn`.
The operator's standing rule is darn by default: `solid` for data risk, a wide change, a bundle or several bugs, else `light`; `docs` for docs, benches, studies and trials.
Tapestry-sized work goes as a `motif` task, never tapestry straight from the board.

## Idea

Rewrite the Tasks section of board-policy so it agrees with ly:board and the operator's rule:
leave `recipe` empty, so the task takes the hub's `default_recipe` (darn); pick the darn profile by the rule above;
propose `motif` for tapestry-sized work; never set `recipe: tapestry` on an entry.
Drop the "loom task" versus darn wording and the rule that darn needs the operator's word.
Check the orch role files and other shipped skills for the same stale wording.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): No test seam: the fix is skill prose

Decision: The bug is fixed in plugins/ly/skills/board-policy/SKILL.md alone, prose only an agent reads; no red-first test is written.

Rationale: No Go code reads the skill's wording, so a test pinning it would check nothing.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
