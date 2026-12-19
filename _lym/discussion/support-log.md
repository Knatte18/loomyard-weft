# Support log — test-cut-webster

## Interview

### Turn 1 — exploration

Autonomous mode: no operator answers.
Four explore subagents mapped the engine's batch tests, the engine's verify, audit and template tests, the CLI's tests, and the fabric cut's method.
Findings that shaped the design:

- `internal/websterengine` holds about 13,300 production lines against 26,300 test lines, `internal/webstercli` about 4,400 against 8,900 (line counts of the merge base, read with `wc`).
- Most engine tests are tier0 over `fakeGit` and `planindex` fakes, which `PATTERN-test-stand-ins` now forbids; the tier1 real-git tests are few and scattered over five scenario rigs.
- The engine has four near-parallel fixtures; the CLI several more built from the same pieces.
- Many rules are already pure inside the packages; the ones a test proves through git or a fake are reset refusals, suspect evidence, the merge and head-reconcile rules, the verify gate's choices, the post-batch outcome and several CLI outcome choices.
- `scankit.RequireFixtureBuilderCap` is reusable as-is; neither package has a cap.
- Cutting tests needs no baseline edit, since a landing lowers a baseline the package beats; only a rise needs `lym gate baseline raise`.
- `PATTERN.md` stands at 13,470 bytes against a headroom line of 15,564 (`internal/pattern/check.go`), so one new entry fits.

### Turn 2 — design, self-decided

Every question below was auto-picked; see the question ledger.
Questions: core package or in-package pure functions; one core or two; fate of `fakeGit`; which tests are kept above tier0; whether to add a PATTERN entry; how the figures are measured.

### Turn 3 — lens review

Every lens fork returned a report: interactions, existing-paths, bound-breaker, walkthrough, board-scope and leanness.

- interactions 1 (refusal words unchecked once wording tests go): fixed; D7 has core rows assert the refusal's kind and way-forward verb, and a `Review:` criterion checks the moved words.
- interactions 2 (one-rig criterion against kept tier2, tier3 and verify tests): fixed; D4 and its criterion exempt the kept tier2 and tier3 tests, and D6 folds the `verify` verb test onto the rig.
- interactions 3 (D3's general rule reaches the verify and gate-fixer scripts): fixed; D3 keeps them under the stand-ins exemption for gate closures and names the bound.
- interactions 4 (import set phrased as a test): fixed; now a `Review:` criterion.
- interactions 5, walkthrough 1, bound-breaker 1, board-scope 1 (D9's before figure: no tier1 baseline exists, mixed sources): merged and fixed; both figures come from whole-package tier1 runs, with today's figures and the tier2 baselines recorded in D9's rationale.
- existing-paths 1 (stale `test-redundancy.md` sections): fixed; D11 and a `Review:` criterion.
- existing-paths 2 (`//lym:seam` marker in `config_test.go`): fixed; D7's last sentence and a plan-writer note.
- existing-paths 3 (`webstercore` has no before figure): fixed in D9.
- walkthrough 2 (the scripted master's grounds: repository modules fill `MasterHandle`): fixed; D3 now rests it on the exemption for an interface several modules fill, scripting seam outcomes only.
- walkthrough 3, bound-breaker 3 (`hubforge` imports `websterengine`, so the rig must be external): merged and fixed in D4.
- walkthrough 4 (does the `planindex` delta move?): fixed; D2 moves only the engine's reading of it, and Scope keeps the delta in `planindex`.
- bound-breaker 2 (`runlevel.go` is also on the file-length ratchet): fixed in Constraints.
- leanness: auto-mode assumptions restated decisions: fixed, cut to a reference and the one unstated bet.
- leanness: D4's fixture list was perishable: fixed, generalised.
- leanness: D7's `Regression330` sentence: fixed, dropped.
- leanness: D2 rationale argued a rejected option: fixed, trimmed.
- leanness: open risk repeated D9: fixed, dropped.
- leanness: Constraints restated decisions: fixed, cut to the task-specific bullets.
- leanness: Scope's out bullet repeats D7: rejected; Scope bounds what the task touches, D7 says which tests go, and the bullet now also keeps `planindex`'s delta out.
- leanness: criterion 7 needs `Review:`: fixed, and checked per deleted test file instead of a sample.
- leanness: plan-writer note conflicted with D9: fixed, aligned.
- leanness: "unchanged in meaning" uncheckable: fixed, "no kept test's expected value changes".

## Rejected alternatives

- Pure functions inside `websterengine` and `webstercli`, no core package: cheaper, but "no I/O" is then held only by review, and the next change can put a read back beside the rule; the fabric and loom splits chose a leaf package for that reason.
- A core per package (`websterenginecore`, `webstercore`): the CLI's rules decide over the same run state, so two cores would split one vocabulary.
- Keeping `fakeGit` to hold tier1 cost down: forbidden by `PATTERN-test-stand-ins`; its tests stay narrow while it exists.
- Moving every already-pure function into the core too: churn with no test gain.
- Cutting the tier3 smoke tests and the tier2 tmux test: they prove the fork guard, a real fork transcript and reed's boot ordering, which no lower tier sees.
- Stating a wall-second target: `PATTERN-test-speed` asks for counts from `lym gate report`.

## Review rounds

### Round 1

- F1 (D11's command refused before measuring): fixed; D11 names the exact command with `-tags integration,tmux` and `./` patterns, pins the tool facts, and names the stderr evidence line.
- F2 (D3's master and verify exemptions are stand-ins): fixed; D3 drops them and keeps `gateFake`'s own seams, D5 moves the run level onto `realMasterStarter` and the verify gate onto `verifytree.Verify`, D10 and the criterion follow.
  This supersedes Turn 3's fixes of interactions 3 and walkthrough 2.
- F3 (D4 leaves the engine's internal tier1 tests homeless): fixed; D4 exempts the git wrapper's boundary tests and sends the other internal tier1 tests through D5 or D7.
- F4 (D9's unscoped cost read): fixed; reads with `--slug test-cut-webster`, with the call's test count and start time.
- F5 (nil-`Git` rule unmeetable): fixed; D3 checks tier0 `git_calls` of 0 instead.
- F6 (PATTERN headroom across concurrent runs): a decision for the run's parent.
- Fixer self-check: the tier0 `--slug` check now names the whole-package tier0 call it reads after; D4's wrapper exemption narrowed to the probe tests; the scripted gate fixers classed as stand-ins; D11's follow-up note placed in the plan-writer notes.

### Round 2

- F1 (the record still added `PATTERN-webster-core`): fixed; D10 keeps only the `webstercore` leaf section, and `## PATTERN changes`, open risk 2 and Scope's, the criterion's and the auto-mode assumption's mentions go, Q5 follows.
- F2 (D5's run-level flow cannot start without stand-ins or an LLM): a decision for the run's parent.
- F3 (D3's no-new-use list left the CLI's and `shuttlefake`'s stand-ins open): fixed; D3 and the fifth criterion name them, and D6 takes fix-plan and fix-verify out of the bracket flow.
- F4 (a carried gate call writes no costs): fixed; D3's tier0 and D9's tier1 calls take `--no-carry`, and D3 names the start-time evidence.
- F5 (D4 missed `auditseverity_test.go`): fixed; D4 states a rule over every other tier1 test in `package websterengine`.

### Round 3

- F1 (D5 still listed the dropped run-level flow): fixed; D5's bullet goes, a sentence below the list says the run level has no flow, and D2 lists the run-level outcomes after the spawn.
- F6 (the bracket flows need the `shuttlefake` stand-ins D3 bars): fixed; D5's bracket narrows to begin-batch, the failed-batch re-check and accept-audit, D6's to begin-batch, recover-batch's re-check path and accept-audit.
  Record-batch, the recover spawn and attach, the uncommitted-paths prompt, the secret-path guard and the parent-merge wedge stay in their existing tests as standing fakes, named in D5 and D6.
- F7 (`TestRun_RefusesBeforeSpawn` stands on fakes D3 deletes): fixed; D3, D4, Scope and their criteria exempt what it builds on.
- Fixer self-check: the exemption covers every test kept as a standing fake, the record, recover and parent-merge tests included;
  `recordAudit` and `writesEngine` join D3's stand-in list; D2 gains record-batch's secret-path outcome;
  accept-audit on a contract file is named with its kept test; D5 states that it keeps three flows against the added entry's four.

## Question ledger

- Q1 Core package or in-package pure functions? Auto-pick: new leaf package `internal/webstercore` (D1). Rationale: matches `fabriccore` and `loomcore`, and its imports make "no I/O" checkable.
- Q2 One core for both packages? Auto-pick: yes (D1). Rationale: one run-state vocabulary.
- Q3 What happens to `fakeGit` and the `planindex` fakes? Auto-pick: deleted, their tests replaced by rows and flows (D3). Rationale: `PATTERN-test-stand-ins`.
- Q4 Which tests stay above tier0? Auto-pick: the flows of D5 and D6, the verify-parity test, the parent-merge wedge test as a standing fake, the tmux test and the smoke tests. Rationale: each proves wiring or a critical break no row can.
- Q5 Add a PATTERN entry? Auto-pick: no; the parent's added entry rules out a PATTERN entry of this task's own (D10).
- Q6 How are the figures measured? Auto-pick: test lines and top-level test counts by file, tier1 git calls from `lym gate report`'s `package_costs`, a rise stated with `lym gate baseline raise` (D9). Rationale: the board entry and `PATTERN-test-speed`.
- Q8 Refresh the redundancy report's sections? Auto-pick: yes, with a `-pkg` run (D11). Rationale: the cut leaves it naming deleted tests; raised by the existing-paths lens.
- Q7 Does the board entry say how much to cut? Resolved from the entry: no percentage; cut what the method allows.
