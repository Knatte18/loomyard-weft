```yaml
lens: fix-proposal
outcome: reported
```

**Proposals fixed as proposed:** F1, F2 and F3.

**Findings**

1. **LOW**: `internal/fabricengine/beamline.go`, doc of `BeamLineCommits`. The reworded doc now speaks of "a worktree pair", but the next lines still read "a squash or merge of each member, each merge from the parent".
   - "Member" is a beam concept. A plain task pair has no members, so the sentence is wrong for the pairs the F3 rewording newly covers.
   - Evidence: the reworded line "lists the commits on a worktree pair's first-parent line" is followed by the unchanged "a squash or merge of each member".
   - The proposal only asked to reword the pair-kind phrasing. The sentence it left alone is now stale for a task pair.

**Checked, no finding**

- **F1, nil `earlierCommits` field:** `cardFixerSpec` now calls `kit.earlierCommits()`, so a kit with a nil field would panic.
  - A kit reaches that call only when `on` is true, and `fixAndRerun` runs only then.
  - In the grep results, `newCardFixer` and the `fixerRig` seam are the only sites that build a kit with `on` true.
  - Both now set the field. The `cardFixerKit{}` returns in `newCardFixer` and `detachrun_test.go:29` carry `on == false`.
- **F1, read at spawn time:** the read now happens after the first gate run instead of before it. The gate does not commit, so the list is unchanged. The closure captures `location`, which stays valid.
- **F2:** removing the static-heading assertion drops no behaviour. `earlierCommitsOfRig` is still asserted, so the earlier-commit fill stays covered.
- **F3, refusal text:** it still names `lym beam create`. A non-beam caller cannot reach it, because `handsOff` requires an origin record (`run.go:590-600`, as the review cites). I did not read that file myself.

**Throwaway repositories:** none created.

**Further tool calls:** none. My context already held every changed file.
