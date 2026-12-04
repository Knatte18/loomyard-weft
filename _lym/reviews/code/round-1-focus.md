---
round: 1
focus:
  - "Is the claim that no agent session starts a whole tmux-tier run, on this machine or the farm, true on every path? Check how `internal/gatecli` decides `runAgent`, and what `--gate` keys, `--upto`, `--card`, `card-verify`, upkeep or other gate runs, and tier commands that take no targets let an agent session start. Compare with the wording in the refusal, the `gatecli` package doc, the orch role, the `lym loom decision add` help, the Code-Review rubric and `_lym/landing/summary.md`."
  - "Do the orch role, the decision-add help and the rubric state the same limit with the same conditions (`go` scoper, tmux tier, no package named, targets-taking command, which sessions) as `tmuxTierRefusal`? Check that the alternative proof each one names is a call that function lets a run agent make."
  - "Does the statement reach every place the board entry's choice needs it? Look for other writers of decisions or findings that can still ask a run's agents for a whole tmux-tier run: `lym loom decision replace` help, the autonomy role file, arbiter and other review rubrics or stencils, and any spec or doc the repository's constraints name for a change to a refusal, a verb's help or a stencil."
  - "Read the new rubric bullet in `contracts/stencils/loom/loom-rubric-code-review.md` as a reviewer would: what happens to a finding that the answer key itself backs with a whole-tier requirement, and does the bullet's placement and wording under `Do not flag` leave that case with a way to reach the parent? Also check that no existing rule of that stencil is weakened or contradicted."
  - "Check the `## Merge danger` section of `_lym/landing/summary.md` against the whole diff: the door call, and whether the one-word blast radius covers everything the changed files can break."
---

Seed pass. The diff changes one refusal string with its test and package doc, and adds the same limit to the orch role, a verb's help and the Code-Review rubric.
The main risk is that these texts promise more, or state different conditions, than the gate enforces.
