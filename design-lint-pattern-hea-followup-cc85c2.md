# Headroom lint charges a beam's merge task for the growth its merge of the beam's parent brings in

`lint-pattern-hea-followup-cc85c2` · Task · enhancement, pattern, gate · starting · Worktree-Create

Depends on: [`lint-pattern-headroom-merge-base`](design-lint-pattern-headroom-merge-base.md)

A task filed by `lym beam merge-parent` forks from the beam and merges the beam's parent branch.
`latestParentMerge` in internal/patternlint/lint.go counts a merge as the parent's only when the lint's base holds the merged commit.
That task's base is its merge base with the beam, which lacks the commit, so the merge raises no limit and the combined growth of PATTERN.md is a finding.
Example, worked by arithmetic and not run: the beam and its parent each add 150 bytes from 200 under the line, and the lint says "cut 100 bytes" though neither side passed the line.

Choose one:
- Tell `Lint` and `BaseAt` the tip of the beam's parent branch too, and count a merge whose merged commit is an ancestor of either the base or that tip.
  The callers are `runLints` in internal/gatecli/failurereport.go, `lintPatternCmd` in internal/loomcli/lintpattern.go, `NewVerifyGate` in internal/loomshed/verifygate.go and `PatternBaseReader` in internal/loomshed/patternplan.go.
  Open: which existing reader resolves the beam's own parent branch from inside the task's worktree.
- Keep the behaviour and add a `Bound:` sentence under `# Merges of the parent` in internal/patternlint/doc.go, saying that a task merging its parent branch's own parent must cut the combined growth.

Left by the ruling on F1 of the code review of `lint-pattern-headroom-merge-base`: that task's goal covers a task's merge of its own parent.
Until this is done, a merge task cuts the named bytes itself, as its body lets it.

The arbiter of run lint-pattern-headroom-merge-base left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the gap: the goal covers a task's merge of its own parent branch, so a beam's merge task stays measured against the headroom line and cuts the combined growth itself; this run changes nothing for it.
