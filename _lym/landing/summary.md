# board-policy: propose tasks under the default recipe

The Tasks section of `plugins/ly/skills/board-policy/SKILL.md` predated `darn` as the default recipe.
It said every task runs through loom and that `darn` needs the operator naming it,
so a session following it set `recipe: tapestry` on tasks, which costs more than the work needs.
It also disagreed with `plugins/ly/skills/board/SKILL.md`, where an empty `recipe` takes the hub's `default_recipe`.

The section now says:

- `recipe` stays empty, and `recipe: tapestry` is never set on an entry.
- A darn task's profile is `docs` for docs, benches, studies and trials;
  else `solid` for data risk, a wide change, a bundle or several bugs; else `light`.
- Tapestry-sized work is proposed as a `motif` task.

The "loom task" versus darn wording, including the fixed-cost bullet, and the rule that darn needs the operator's word are gone.
The rules on raddle-filed recipes, ladder profiles and bundling notes by package are unchanged.

`docs/research/board-policy-darn-default.md` reports the finding and where else the wording was checked:
the other shipped skills, the orch role files and the stencils held nothing else stale.
The raddle stencil's `solid` cases do not name several bugs; it is left as it is.

No test is added: the change is instruction prose that only an agent reads, and no code reads its wording.

## Merge danger

**Door:** two-way
**Blast radius:** board
