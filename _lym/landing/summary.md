# Cut the setup context of review, fix and writer sessions

Every agent session a run starts carries a fixed setup before its own work: Claude Code's launch, the preloaded skills and the role's prompt file.
The study `docs/research/tokens/setup-context-2026-12-09/report.md` measured that setup by source and role and ranked the cuts in its section 6.
This change makes the ranked cuts that keep one tool set for every session and lie in this repository: ranks 2, 4, 6 to 10 and 12.

## What changes

- **Rank 2, Code-Bouncer rubric.**
  The seed and judge passes read only the dimension names and the finding classes of the Code-Review rubric, yet carried all of it.
  The new stencil `loom-rubric-code-review-brief` holds the dimension names one per line, the heads of the `Do not flag` list,
  the amendment note and the finding classes with their meanings.
  The Code-Bouncer rows of the darn, sampler and arras recipes name it as their `rubric_stencil`;
  the Code-Burler-Review rows keep the whole rubric.
- **Ranks 4 and 8, the PATTERN index.**
  The judge's directive (`pattern-directive-judge`) no longer inlines `PATTERN.md`.
  It keeps the declared changes and its gating rule for a finding that cites an entry,
  and reads `PATTERN.md` only to weigh an entry a finding cites.
  The gate fixer gets a new `RoleFixer` directive (`pattern-directive-fixer`), which points at `PATTERN.md`
  and has the fixer read the entries that touch a fix going beyond the lines a failure names.
  The implementer, reviewer, orchestrator and designer directives still inline the overview,
  so the Code-Review reviewer and every role that writes code keep the constraints in their prompt.
- **Rank 6, Bouncer skills.**
  `bouncer-judge` and `bouncer-seed` preload no skill in `internal/agentconfig/template.yaml`, which covers the verify pass too.
  With no skill to load, the session scope turns the scribe plugin off for them, as for the arbiter and the tackler.
- **Ranks 7 and 10, the parent passage.**
  The run-parent block of the parent directive, how a session keeps the decision record of a run it parents, moves into its own stencil.
  `parentdirective.Directive` still renders it; the new `parentdirective.Ask` renders the parent variant without it.
  A seat table picks its lead's form through the new `seatengine.Table.ParentForm`.
  The Code-Review and Parent-Align review and fix seats, the change describer, the landing fixer and the weaver use `Ask`.
  The Bouncer seed, judge and verify passes, the gate fixer, the fix review and the conflict session use the short hand-back form;
  none of them posted to its parent in the measured week, and the trust rule for incoming mail stays in the appended system prompt.
- **Rank 9, the git status snapshot.**
  Every run session's settings document sets `includeGitInstructions` to false.
  Claude Code documents that this leaves out the git status snapshot and the built-in commit and pull request instructions.
- **Rank 12, the writer's conditional passages.**
  `A bug entry` and `The sealed expectation` move out of `darn-template-write` into two fragments.
  `darnengine.DarnTable` renders the bug passage only when `DarnInputs.BugEntry` is set, from the entry's `bug` label,
  and the expectation passage only when `DarnInputs.ExpectationSealed` is set, when `_lym/drift/expected.yaml` exists at the writer's start.
- The study's preamble and its index entry record the outcome.

## Design decisions

- Rank 3, dropping the unused agent types from the listing, is left out.
  Claude Code documents a `permissions.deny` entry such as `Agent(Explore)` as stopping that subagent from starting,
  but not as removing it from the listing, and no session could be launched here to check it.
  One launch with those deny entries, reading whether the listing still names the denied types, settles whether the cut works.
- Rank 9 relies on Claude Code's documentation alone, for the same lack of a launch;
  a setting that does not drop the snapshot costs nothing.
  It also drops the built-in commit and pull request instructions, which the study's table does not count.
- Rank 11, the nicknames section, is left out.
  That text is the hub's own instruction entry, not code here, and moving it off the worktree file would also drop it from the board session, which talks with the operator.
- Ranks 1 and 5 break the rule that every session carries the same tool set, and rank 13 is a change in the scribe plugin; none is made.
- Rank 4 applies to the one judge directive, so the Plan and Discussion Bouncer judges lose the inlined index too.
  Their reviewers keep it, as the Code-Review reviewer does.
- Rank 8 keeps a short pointer directive rather than none, so a gate fixer still learns where the constraints are and that a fix breaking one is wrong.
- The parent passage's split leaves `Directive`'s output byte for byte as before; `Ask` returns that text up to the run-parent block.

## Tests

`parentdirective` gains a test for `Ask` and a missing-stencil row for the run-parent block.
`seatengine`'s prompt test checks the lead's directive under each `ParentForm`.
The pattern directive test covers the fixer role and checks that the judge and the fixer point at `PATTERN.md` in place of the overview.
The Bouncer judge test now checks that the judge prompt carries no inlined overview.
The darn table test checks that both conditional passages are absent by default and present when their inputs are set.
The rubric test covers the brief rubric's markers, and the claude settings test checks `includeGitInstructions` is false.
Each touched package builds and passes `go vet`; the test suites run in the verify step after this description.

## Merge danger

**Door:** two-way
**Blast radius:** prompts
