# Cut the setup context of review, fix and writer sessions

Every agent session a run starts carries a fixed setup before its own work: Claude Code's launch, the preloaded skills and the role's prompt file.
The study `docs/research/tokens/setup-context-2026-12-09/report.md` measured that setup by source and role and ranked the cuts in its section 6.
This change makes the ranked cuts that keep one tool set for every session and lie in this repository: ranks 2, 4, 6 to 8, 10 and 12.

## What changes

- **Rank 2, Code-Bouncer rubric.**
  The seed and judge passes read only the dimension names and the finding classes of the Code-Review rubric, yet carried all of it.
  The new stencil `loom-rubric-code-review-brief` holds the review range, the dimension names one per line,
  the heads of the `Do not flag` list, the amendment note and the finding classes with their meanings.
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
- **Ranks 7 and 10, the parent passage.**
  The run-parent block of the parent directive, the rules for a session that parents a run of its own, moves into the stencil `parent-directive-run-parent`.
  `parentdirective.Directive` still renders it; the new `parentdirective.Ask` renders the parent variant without it.
  A seat table picks its lead's form through the new `seatengine.Table.ParentForm`.
  The Burler review and fix rows of every recipe, the change describer, the landing fixer and the weaver use `Ask`.
  The Bouncer seed, judge and verify passes, the gate fixer, the fix review and the conflict session use `HandBack`.
  In the week the study measured, no judge or seed posted to its parent and one of 270 gate fixers did;
  the trust rule for incoming mail stays in the appended system prompt.
- **Rank 12, the writer's conditional passages.**
  `A bug entry` and `The sealed expectation` move out of `darn-template-write` into two fragments.
  `darnengine.DarnTable` renders the bug passage only when `DarnInputs.BugEntry` is set, from the entry's `bug` label,
  and the expectation passage only when `DarnInputs.ExpectationSealed` is set, when `_lym/drift/expected.yaml` exists at the writer's start.
  `wireDarn` reads the entry's labels for this; a failed read keeps its own way forward.
  The stencils preflight reads both fragments by the names `darnengine.ConditionalPassageStencils` returns,
  so a missing fragment fails before a run that needs it.
- The study's front matter and its index entry in `docs/research/README.md` record the outcome.

## Design decisions

- Ranks 3 and 9 are left out until one launch checks each.
  Rank 3 relies on a `permissions.deny` entry such as `Agent(Explore)` dropping that agent type from the listing;
  Claude Code documents such an entry as stopping the subagent from starting, not as removing it from the listing.
  Rank 9 relies on `includeGitInstructions: false` dropping the git status block, which no launch has shown.
  The `claudeengine` settings document is unchanged against the merge base.
- Rank 11, the nicknames section, is left out.
  That text is the hub's own instruction entry, not code here, and moving it off the worktree file would also drop it from the session that talks with the operator.
- Ranks 1 and 5 break the rule that every session carries the same tool set, and rank 13 is a change in the scribe plugin; none is made.
- Rank 4 applies to the one judge directive, so every Bouncer judge loses the inlined index, not only Code-Review's.
  Each judge still reads `PATTERN.md` for an entry a finding cites, and their reviewers keep the inlined overview, as the Code-Review reviewer does.
- Rank 8 keeps a short pointer directive rather than none, so a gate fixer still learns where the constraints are and that a fix breaking one is wrong.
- The parent passage's split leaves `Directive`'s output byte for byte as before; `Ask` returns that text without the run-parent block.

## Tests

`parentdirective` gains a test for `Ask` and a missing-stencil row for the run-parent block.
`seatengine`'s prompt test checks the lead's directive under each `ParentForm`.
The pattern directive test covers the fixer role and checks that the judge and the fixer point at `PATTERN.md` in place of the overview.
The Bouncer judge test checks that the judge prompt carries no inlined overview.
The darn table test checks that both conditional passages are absent by default and present when their inputs are set.
A `loomcli` wiring test checks that the stencils preflight refuses a missing bug-entry fragment.
The rubric test covers the brief rubric's markers and its review range.

## To check by hand

- Launch one session with `permissions.deny` entries for the unused agent types, and read whether the listing still names them (rank 3).
- Launch one session with `includeGitInstructions: false` in its settings, and read whether the git status block is gone (rank 9).
- Confirm that the Bouncer judges, which now read `PATTERN.md` by pointer, still weigh a finding that cites an entry at its gating level (`contracts/stencils/pattern/pattern-directive-judge.md`).

## Merge danger

**Door:** two-way
**Blast radius:** prompts

Most of the change is prompt text, but `wireDarn` now reads the entry's labels and stats `_lym/drift/expected.yaml` before it builds the writer's table,
and the stencils preflight refuses a stencils directory that lacks either conditional fragment.
A fault there stops the writer's step or the preflight, not only a prompt.
