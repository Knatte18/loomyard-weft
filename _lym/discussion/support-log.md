# Support log — loomcli-test-restructure

## Interview

The session ran autonomously with no advisors; every question below was settled by an auto-pick, recorded in the question ledger.

### Turn 1 — exploration

Read the entry, the board, `lym loom peers` and the `gate-speed` project's members.
`test-git-call-sources` measures seven other packages and leaves `internal/loomcli` to this task, fixture cost included.
Four explore subagents reported on: how the gate counts git calls; the rules still inline in `internal/loomcli`; which git reads run as processes; the test families, templates, builder cap, ratchet and tier2 tests.

Findings that shaped the design:

- `costkit` gives one cost line per test binary, with no per-test split; `internal/loomcli` has no trace switch like fabric's.
- A filtered `lym gate test --tier 1 ./internal/loomcli -- -run <pattern>` prints that line for the selected tests, so a per-family count is a set of filtered gate runs.
- `internal/loomcli`'s own ref and HEAD reads are go-git already, and the one git-process read it makes itself is the history walk `IsAncestor`, pinned in `cmd/lym/gitrepoboundary_test.go`.
- About 14 template registrations; each is built once per binary and costs hundreds of git calls.
- `internal/loomcore` holds ten decisions; the 2026-12-10 study found the costly decisions in `internal/landingshed` and `internal/runpusher`, proved again through loomcli's verbs.

### Turn 2 — measurement

Ran eleven filtered tier1 gate runs and one tier2 run; the figures are in the record's Constraints.
The families measured alone sum to 21,309 git calls against 19,376 for the package: templates two families share are counted in both.
The await family alone exited 1: a `lym loom pusher` was left running under one of its hub copies.

### Turn 3 — design questions, auto-picked

1. Which reads move in process? Recommended: none (D8), with the evidence from code and the boundary rule. Alternative: an in-process `IsAncestor` through go-git, rejected below.
2. How to split? Recommended: one task per family, a template task first and a closing task last (D1). Alternatives below.
3. What do the remaining tests enter through? Recommended: cobra verbs, exported functions and the wiring's deps constructors (D9).
4. Targets? Recommended: tier1 at most 10,000 git calls and processes, tier2 at most 12,700 git calls, tmux and sleep held (D10). The family bars come from the share of each family's subtests D3 to D7 keep.
5. How to keep the cut from eroding? Recommended: a `PATTERN-loom-core` entry (D11).

### Turn 4 — lens review

Six forks reviewed the first draft; every one returned a report. Findings, merged across lenses:

- interactions 1, walkthrough F1, bound-breaker 4 (D9 against D5 and D7: kept seam steps enter through unexported deps constructors no tier1 verb reaches): fixed; D9 admits the wiring's deps constructors with a stated bound.
- interactions 2 (no task owns the gap between the summed bars and the package target): fixed; G cuts further steps of any family, and the bar rule moved into D10.
- interactions 3 (unused test exports in `export_test.go` have no owner): fixed; G removes them.
- interactions 4, bound-breaker 3 (B and C may both add rows to the same `internal/landingshed` file): fixed; each task's rows go in a new file of its own, and C got the row-first clause.
- interactions 5 (A has no bar): fixed; A's package count must not rise.
- interactions 6 (no task named for the ahead await's real-merge step): fixed; F keeps it.
- interactions 7 (the PATTERN line is narrower than D9): rejected; the background file carries the engine-owned case and the line is at the length cap.
- interactions 8, walkthrough F5 (the resume refusal test in F has no bar, and D7's bars name no pattern): fixed; the test stays outside every family, and D7's criteria name their patterns.
- walkthrough F2 (bars measured before A enlarges templates): fixed by D10's rule that a family over its bar cuts further steps and G closes any gap; the bars stay absolute.
- walkthrough F3 (B and C might touch `landingdeps.go`): fixed; D3 and D4 leave it to D.
- walkthrough F4, existing-paths 1, bound-breaker 5 (the pusher fix is unbound and its cause guessed; the await fixture has no `waitForFixtureProcessesToExit`): fixed; D2 ends leftover processes in the cleanup every hub copy goes through, Constraints state what is known and not, and the criterion runs each family alone three times.
- walkthrough F6, bound-breaker 2 (`HasCommit` is no walk; the go-git claim is unpinned): fixed; D8 gives its right reason and pins go-git v5.19.1's `Commit.IsAncestor`.
- bound-breaker 1 (git calls attributed to writes without a split; fabric reads beneath the verbs run git): fixed; D8 states only what the code shows, and Scope puts the engines' reads out.
- bound-breaker 6 (D2's rationale a non sequitur): fixed; it cites the study's 6,133 of 16,334.
- bound-breaker 7 (D11 compared two counters): fixed; it compares traced counts with each other.
- bound-breaker 8 (tier2 includes tier1, unstated): fixed in D10.
- existing-paths 2, board-scope 3 (file-length ratchet and design conflict with `run-machinery-core` and `autonomy-two-levels`): raised as an open risk for the parent, since answered; see Q7 of the question ledger.
- existing-paths 3 (lowered baselines meet other tasks): rejected; that is the ratchet working as PATTERN-test-speed states, and no decision of this record changes it.
- existing-paths 4 (tier2 sleep bar below today's latest 19): fixed; D10 holds sleep to the ratchet's allowance over 16.
- existing-paths 5 (tier1 has no baseline): fixed in D10 and Constraints.
- board-scope 1 (aim 2 declined): raised as an open risk for the parent, as the lens asks, since answered; see Q1 of the question ledger.
- board-scope 2 (`gate-package-rat-followup-6a6f0c` adds counters and raises): fixed; D10's figures are under today's counters and that task's raise is its own.
- board-scope 4 and 5 (D9 narrowed to tier1 and tier2; engine-owned rules stay in their engines): fixed as auto-mode assumptions.
- leanness 1 (a rule in Open risks): fixed; moved into D10.
- leanness 2 (D1 criterion unchecked by the change): fixed; reworded to what the record holds.
- leanness 3 (perishable key list in D2): fixed; dropped.
- leanness 4 (Scope restating D8): fixed; replaced by the engines' reads, which D8 does not cover.
- leanness 5 (auto-mode bullet restating D7): fixed; dropped.
- leanness 6 (notes bullet restating Constraints): fixed; dropped.
- leanness 7 (criterion naming no decision): fixed; dropped, with tier0 rows named in D3 to D7.
- leanness 8 (D8's Review half): fixed; dropped.
- leanness 9 (arithmetic in D10's rationale): fixed; the overlap figure moved to Turn 2.
- leanness 10 (Turn 3 and the ledger repeat the picks): rejected; the ledger must record each auto-pick, and Turn 3 carries the alternatives.

## Rejected alternatives

- **An in-process `IsAncestor` or `CommitsNotIn` through go-git.** go-git's ancestry walk decodes every commit, so a false answer walks the whole history; PATTERN-gitrepo-client-boundary keeps such reads in git.
- **A per-test trace switch in loomcli's test main, like fabric's, as a first task.** The filtered gate runs give the per-family count the entry asks for through the package's cost line, without new test code.
- **One task for the whole restructure.** The entry asks for a split, and the families' files are disjoint once the templates are shared, but for the file-length ratchet D and E both lower, which puts E after D.
- **Template sharing inside each family task.** Every family file registers or copies a template, so parallel family tasks would edit the same helper files.
- **Cutting the four tier2 tests.** Their rules are tier0 rows already; what they check needs live tmux panes.
- **Moving landing queue rules into `internal/loomcore`.** `internal/landingshed` owns them and its tests hold them; a second copy in loomcore would duplicate the rule.
- **Moving the goto guards of `finalizeguard.go` and `settledguard.go` into `internal/loomcore`.** They already take their reads as injected functions and are tested at tier0.
  The dirt refusal's text is `landingshed.DirtyParentRefusal`, and `settledSegmentGuard` reads `shedadapters.SettleLive` lazily, which a standard-library-only core without I/O cannot hold.
  No `finalize_queue_*` test calls either guard, so the move would cut no git call.
- **Lowering the builder cap in each family task.** Every task would edit `internal/loomcli/builderbudget_test.go`; G sets it once from the final scan.
- **Driving every seam through a cobra verb.** No tier1 verb reaches the seams of `landingDeps`, `driftDeps` and `parentLockDeps`; only `lym loom drive` with a live driver does, at tier2.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (auto-pick): reads moved in process: none, D8. Reason: already in process or pinned to git by the boundary rule; the record's added entry "Aim 2 answered by D8; engine reads stay out" answers the aim.
- Q2 (auto-pick): split into tasks A to G with A first, E after D and G last, D1. Reason: files disjoint but for the file-length ratchet D and E share, measured order.
- Q3 (auto-pick): "exported verbs" read as cobra verbs, functions loomcli exports for callers, the wiring's deps constructors and the `loomCLI` wiring members, D9.
- Q4 (auto-pick): targets of D10 from the measured counts and the share each family keeps.
- Q5 (auto-pick): a new PATTERN entry, D11, since earlier cuts did not hold.
- Q6 (auto-pick): the await family's leftover pusher goes into task A, D2, rather than a separate bug note, because A changes the hub-copy cleanup anyway.
- Q7 (answered): whether D and F depend on `run-machinery-core` and `autonomy-two-levels`, which also change `internal/loomcli`.
  The record's added entries "Task A depends on autonomy-two-levels, so the whole split runs after both autonomy tasks (F11)" and "D, E and F wait on run-machinery-core and autonomy-two-levels" answer it: A waits for `autonomy-two-levels`, and D, E and F name both tasks.
- Environment: every gate run passed but the await family's, which exited 1 on the leftover pusher; nothing outside the output files was changed.
