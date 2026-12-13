```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-1 change set agrees with the sibling decisions, criteria and cross-references it touches.

Findings:

1. **MEDIUM:** D10's `webster-reset` route contradicts D10's own rule and the PATTERN text.
   - Changed text: D10 says "A host run of either kind holds D7's rules: it moves no ref but the own branch, by compare-and-swap". It also routes `lym webster reset --to report-head` as a `webster-reset` run.
   - The new plan-writer note says that reset "moves the remote task branch, then resets the code store". `PATTERN-tent-git-writes` says the host never goes "below its pushed tip".
   - The webster reset that D10 now routes to the host moves the origin branch and rewinds below a pushed tip. That breaks D10's "no ref but the own branch" and D6's floor rule, and D10 states no exception for either.
   - Evidence: decision-record D10, the "Notes for the plan writer" bullet on `ResetPairCode`, the `## PATTERN changes` `PATTERN-tent-git-writes` line, and `internal/webstercli/reset.go:150` (the remote move before the checkout reset).

2. **MEDIUM:** D10's host runs miss the symlink-swap and gitlink bounds that D7 gained.
   - D10 lists which D7 rules the gated runs hold: CAS on the own branch, the second parent, and `merge-stage` staging as D7's stage does.
   - It does not name D7's tenter confinement for worktree-touching git. That leaves out `merge-in`'s conflict writes, `merge --abort`'s checkout and webster reset's `resetHardTo`.
   - So the fixes for F10 (and for F4 on `merge-in` over a planted gitlink) stop at D7 and never reach D10's host runs.

3. **MEDIUM:** The PATTERN-strand-broker line and its Constraints bullet still say strand requests carry no caller text.
   - The new `fabric-merge` gated kind is a `start` request that carries the `merge-stage` paths.
   - The fixer updated only the review criterion ("the `fabric-merge` kind's paths included").
   - The `## PATTERN changes` line still reads "strand requests carry no caller text". The `PATTERN-strand-broker` Constraints bullet still names only D5 as the kind that carries caller text.

4. **MEDIUM:** D4's new rationale claims more than D7's new bound grants.
   - D4: "A root-relative pathspec leaves the host nothing to resolve through a directory the tent could have swapped for a symlink."
   - D7's Bound: the tent "can swap a directory for a symlink between git's leading-path check and its use".
   - A pathspec `sub/file` still walks through `sub`, so D4's sentence asserts a guarantee that D7 says does not hold.

5. **LOW:** D6's rationale is stale after D7's confinement.
   - D6 still says a nested repository's filter is one "that the host's `git add` would run unconfined". D7 now runs the host's add under a tenter confinement.

6. **LOW:** D6's definition of a ref-moving reset contradicts the sentence that follows it.
   - D6: "A ref-moving reset is one whose target differs from the own branch's tip." The next sentence says a reset given no commit or `HEAD` "is never ref-moving", even when the commit that HEAD resolves to differs from the tip.
   - The definition should carve that case out itself.

7. **LOW:** The way-forward text was not updated for merge tasks.
   - D4's refusal message still names "lym's run for merges".
   - D6's in-progress refusal of a commit during a merge names no way forward.
   - A tented merge task's writer that hits either needs `lym fabric merge-in` or `lym fabric merge --continue`, which D10 now routes.

No throwaway repositories were created, and no further tool calls were made.
