# Cold gate fixers fix a stale allowlist entry, not the code it allows

A card gate failed on the uncontained-write guard in `cmd/lym` after an earlier card moved an allowlisted write to a new file.
The cold fixer cleared the failure by changing the write's behaviour, when only the guard's allowlist entry was stale.
That fixer saw nothing but the uncommitted diff of the card it was fixing, and no rule told it to prefer the allowlist.

## What changes

- **The card fixer sees the earlier commits.**
  `newCardFixer` lists the commits the task branch holds beyond its parent branch, through `fabricengine.BeamLineCommits`, and the card body renders them under `## The earlier commits`.
  `renderEarlierCommits` writes one item per commit, a 12-character object name and the subject, oldest first, and leaves out commits that only change the pair's records.
  A branch with none renders `none`.
  A list that cannot be read is logged and renders a line pointing at `git log`, so the fixer still starts.
- **A shared stale-allowlist rule.**
  The new fragment `gatefix-fragment-stale-allowlist` tells a fixer to read the commits behind a guard failure first.
  When a commit moved or renamed the allowed site, the fixer updates the entry and leaves the code alone.
  It never changes product behaviour to satisfy a guard, and when it cannot tell a stale entry from a real fault it changes neither and names the choice in its reply.
  The card and darn fixer bodies include it, as do the Webster and Weaver plan-level verify fixer bodies: every cold fixer that changes code.
  The plan and discussion fixers edit no code and do not include it.

## Design decisions

- The commit list is given to the card fixer alone.
  The darn fixer commits on the same branch and sees its history with `git log`, and the verify fixers' reports already name the commits behind a failure; the shared rule tells each of them to read those commits.
- The list reuses `fabricengine.BeamLineCommits`, which reads any pair's first-parent line beyond its parent branch, rather than adding a second git reader to fabric.

## Tests

- `TestRenderEarlierCommits` pins the list's form: no commits, records-only commits alone, and code commits in line order with subjects cut at the first line.
- `TestRunWithFixer/RedCallIsFixedAndRerun` now checks that the spawned fixer's prompt carries the kit's earlier-commit list and the stale-allowlist rule.
- `TestStencils_TopLevelMarkers` pins the card body's new `earlier_commits` marker and the fragment's empty marker set.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
