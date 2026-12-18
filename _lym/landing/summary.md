# State the rules writers and reviewers share once each

The stencils stated several rules separately to the agent that writes something and to the agent that reviews it,
and the copies had drifted apart.
Each of these rules now has one shared text, which its writers and reviewers include, print or point to.
This carries out the shared writer and reviewer rules of `docs/research/one-instruction-per-job.md`
(jobs 1 to 3 on the stencil side, 5, 6, 20 and 21, and row 10 of its first table).
The tmux-tier rule keeps two copies in its own words, in `contracts/orchrole/role-run-calls.md`
and `contracts/stencils/autonomy/autonomy-kind-run-post.md`.

| Rule | Its one text |
| --- | --- |
| What a run is refused: its own board entry, filing or promoting tasks, hub-wide config writes, a whole tmux-tier run | new fragment `loom-fragment-run-limits` |
| A change description's content | `loom-final-summary-spec.md`, which gains a `## Content` section |
| What every plan card keeps | new fragment `loom-fragment-card-claims` |
| The `## Rename mechanic` section | new fragment `loom-fragment-rename-mechanic` |
| What a design agent may write | new fragment `loom-fragment-design-write-limits` |
| A raddle proposal's field forms | the raddle proposal spec; the raddle agent's stencil stops restating them |

The `jobPhraseRows` table in `contracts/stencils` gains a row for each, so a new copy of a telling phrase fails the scan.

Behaviour that changes:

- New verb `lym loom description-rules` prints the hub's copy of the final-summary spec from any worktree.
  The describe writer, its reviewer, the beam describe stencil and the beam orch role use it instead of their own lists.
  The darn writer and the code-review rubric point at the deployed spec.
- The 72-character title cap now stands in the spec, so it reaches every writer, the darn writer and beam descriptions included.
- Texts that had only part of the run limits now include the whole set, such as the arbiter, the review-file format,
  the sampler and the code-review rubric.
- The conflict-resolution prompt is now read through `stencilstore.ReadForEngine`,
  so the `loom-fragment-tooling-names` fragment it includes resolves.
- `loom-plan-spec.md` no longer restates what a card is or the rename mechanic.
  It names the stencil that holds each and where that stencil is deployed.
- `HubOfCwd` moves from `internal/beamcli` to `internal/specverb`, shared by `lym beam triage-rules` and `lym loom description-rules`.

## Design decisions

- The final-summary spec is printed by a verb rather than included as a fragment,
  so a reader with no path to the hub's specs directory, such as a beam's orch, gets the same text.
- `loom-block-plan-cards` includes two fragments, which puts them two include levels deep.
  Neither may include a fragment of its own.
- The run-limits fragment states the limits and who acts instead.
  Each includer says only what its own reader does about a breach.

## To check by hand

- `contracts/specs/loom-plan-spec.md`: a reader of the spec alone must now open
  `loom/loom-block-plan-format.md` or `loom/loom-fragment-rename-mechanic.md` under the hub's `_lym/stencils/`
  to read what a card is or the rename mechanic.
  Check that those pointers are enough.
- `contracts/stencils/loom/loom-fragment-run-limits.md`, the own-board-entry bullet:
  it states when the run's parent records a dropped step (before a Code-Review round) or rules on it (after one).
  Check that this agrees with the timing lines in the darn writer, plan writer and reviewer texts that include it.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
