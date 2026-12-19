```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer applied as proposed (F2, F4, F6, F8, F9).

**1. MEDIUM: the F2 clause credits work to packages that did not get it.**
- **Changed text:** the `loomcli-pair-beam-git-cut` clause in the `outcome` of `docs/research/test-git-call-sources.md` (lines 44-48), and its copy in the Outcome line of `docs/research/README.md:600`.
- **What the clause says:** the task "built a primed pair template and folded hand-over, leftover and dobby run tests", then lists the fall "in each package", including `internal/loomcli` from 5,447 to 5,058.
- **loomcli:** none of those changes touched it. Its fall came from the landing flows copying the queue hub template and from dropping two templates (commit `06b9318e0` and `_lym/landing/summary.md`, "What changes"), and the clause names neither.
- **The study's scope:** `test-git-call-sources.md:55` says "`internal/loomcli` is left out, since its own restructure covers it." A bare loomcli figure therefore reads as one of the seven studied packages.
- **"leftover":** those tests were not folded. The orphan steps only copy a different template, and `git diff 100899c56 HEAD -- internal/pairteardown` shows no leftover `func Test` or `t.Run` line added or removed.
- **A sound form:** say pairteardown hands over from copies of a primed pair template and beamcli reads its dobby runs in one flow. Give loomcli's change separately, saying its landing flows copy the queue hub template.

**2. LOW: the F2 beamcli after figure is not for the tree that lands.**
- **Changed text:** "from 2,598 to 1,855 in `internal/beamcli`" in the same two places.
- **Problem:** the F1 fix added a `git tag -d` call after that measurement. `summary.md` now says so, but the study and index do not, although earlier entries there state this ("not on the tree that lands").

No findings on F4 (17 matches the base pair adds), F6, F8 or F9.

Throwaway repositories created: none.

Tool calls:
- One `grep` of the study plus one `git diff` of `internal/pairteardown`: my context held only the study's preamble and not which pairteardown tests the branch folded.
