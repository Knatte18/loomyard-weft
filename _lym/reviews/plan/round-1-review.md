---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/19-cli-wiring-flow.md
    summary: "Card 19 plans t.Parallel for the standalone and wrongly-entered-hub steps, which must set process-global env (XDG_STATE_HOME, LOCALAPPDATA, LYM_TRACE) and the logger's durable sink. That breaks PATTERN-test-speed, and t.Setenv panics under t.Parallel."
    fix: "In card 19's Intent, replace 'The standalone step changes no process-global state, so the test and its steps call t.Parallel, each over its own rig copy or temp directory.' with these steps. (1) The standalone step redirects XDG_STATE_HOME and LOCALAPPDATA to temp directories with t.Setenv. It sets LYM_TRACE=1 and registers t.Cleanup(func() { logger.SetDurableSinkDir(\"\") }), as internal/webstercli/cli_integration_test.go's TestCommand_StandalonePreRun_TargetDirectoryUnchanged does, so the standalone pre-run's state tree and trace file land under the test's own state home. (2) The wrongly-entered-hub step drives Command() through clihelp.ExecuteIn from a subdirectory of the rig copy's prime worktree. It redirects XDG_STATE_HOME and LOCALAPPDATA and asserts both stay empty, as TestCommand_WronglyEnteredHub_Refuses does. (3) Therefore TestWiringFlow and those two steps do not call t.Parallel, and a comment at the test names XDG_STATE_HOME, LOCALAPPDATA, LYM_TRACE and the logger's durable sink dir. The fabricSync and stale-stamp steps touch no process-global state and may still run t.Parallel under a serial parent."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/19-cli-wiring-flow.md
    summary: "No flow holds the subpath-anchored pre-run rule of TestPersistentPreRunE_PlanDirAnchoredAtSubpath (verbs_test.go:1982), which cmd/lym/pathrules_test.go:59 names as its proof. Card 21 deletes its fixture seedPersistentPreRunFixture and points the comment at an unnamed holder."
    fix: "Card 16 adds two Create entries: `plan:internal/webstercli#cliRigSubpathTemplate` -> `var cliRigSubpathTemplate *hubforge.Registration`, a hubforge.Registration whose Base is a hub at anchor `backend` with the batcher config TestPersistentPreRunE_PlanDirAnchoredAtSubpath seeds; and `plan:internal/webstercli#newCLIRigAtSubpath` -> `func newCLIRigAtSubpath(t *testing.T) *cliRig`. Card 19 lists `plan:internal/webstercli#newCLIRigAtSubpath` under Uses. Its Intent adds a step: the pre-run, entered with clihelp.ExecuteIn at the anchor, resolves the plan directory under the `backend` anchor, asserting what TestPersistentPreRunE_PlanDirAnchoredAtSubpath asserts. Its last paragraph names that test among those it holds. Card 21 step 7 names TestWiringFlow's subpath step as the holder in the cmd/lym#pathRules comment. These target changes pass `lym loom validate-plan --overlay` together with F5's and F9's. Unverified: whether a Registration's Base can carry the batcher config, or whether its Build must write it through configengine.Set."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/22-builder-caps-and-figures.md
    summary: "Card 22 leaves to be found out while it runs whether a tier0 test reaches git, and then plans to move such a test to tier1. That edits test files outside card 22's targets, after the cut cards that own those files."
    fix: "Delete from card 22's step 2 the sentences from 'When it is not 0, find the tier0 test that reaches git' to 'read the figure again'. Record the fact in their place. Per the decision record's D3, the report read without --slug shows 0 for both packages' tier0 git_calls today. No card adds a tier0 test that reaches git, and cards 15 and 21 own moving any test that does (card 15 step 3, card 21 step 4). So card 22 only reads and states the figure. If the figure is not 0, the card's work has failed and the run's own gate failure names it; card 22 plans no edit for it."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/18-cli-reset-flow.md
    summary: "Card 18's host-run steps through ResetForTent need setup that neither rig card 16 nor card 18 names, and card 21 deletes newHostResetFixture, which holds it today. That setup is tenter installed and approved, the host git policy, a replaced HOME, XDG_STATE_HOME and CLAUDE_CONFIG_DIR with a .gitconfig, Master's transcript, and a second code and records branch on both origins."
    fix: "Add to card 18's Intent: before the host-run steps, the test calls lymbin.InstallTenter (before HOME is replaced, since its build needs the real HOME), then sets HOME, XDG_STATE_HOME and CLAUDE_CONFIG_DIR with t.Setenv and writes the .gitconfig. It then calls lymbin.ApproveTenter over hostrunkit.InstallHostGitPolicy for the rig copy's hub path and hostrunkit.WriteMasterTranscript for the session state.json names. It pushes a second code branch and a second records branch to the rig copy's origins, with one unpushed commit on the second code branch, as internal/webstercli/hostreset_test.go's newHostResetFixture and TestResetForTent_MovesOnlyTheOwnBranch do, so the 'own branch alone' assertion has a branch to leave alone. Name HOME, XDG_STATE_HOME and CLAUDE_CONFIG_DIR in the serial-test comment beside the two tent variables. Unverified: whether these kit calls raise card 22's builder-call count beyond what the plan expects; they are gitkit calls only where the branch pushes use gitkit."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/15-engine-cut.md
    summary: "Card 15 deletes production functions nothing calls after the cut. If any sit in runlevel.go or recoverbatch.go, the exact ratchet in cmd/lym/filelength_test.go:85 fails the card's gate, and card 15 does not target cmd/lym#fileLengthRatchet."
    fix: "Add `cmd/lym#fileLengthRatchet` to card 15's **Edit:** list. Add to its Intent step 5: when the deletion shortens internal/websterengine/runlevel.go or internal/websterengine/recoverbatch.go, lower that file's ratchet entry to the length it leaves, or remove the entry once the file is within the 1000-line cap. This target change passes `lym loom validate-plan --overlay` together with F2's and F9's."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/18-cli-reset-flow.md
    summary: "Card 18 does not say whether the tented step wires the rig's websterCLI before or after setting tenting.InsideEnv and tenting.CodeStoreEnv. The no-broker refusal (internal/webstercli/reset.go:368) depends on the runner hub wiring builds."
    fix: "In card 18's session-side tented step, state that the step wires the rig copy's websterCLI in hub mode first, and only then sets tenting.InsideEnv and tenting.CodeStoreEnv with t.Setenv before it drives the reset verb, in the order internal/webstercli/hostreset_test.go:298-308 uses today."
  - id: F7
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/20-cli-verify-flow.md
    summary: "Card 20 deletes verifyGateConfig 'with no caller left' and keeps every TestVerifyVerb expected value. Yet the GateConfigRefusalIsTheError subtest calls verifyGateConfig with an undeclared tier and writes gate.yaml bytes, and removes gate.yaml, whose effect on a rig hub's layered config is unread. The card leaves to the run whether configengine.Set can reach either refused shape."
    fix: "Settle both cases in card 20 now. (1) For 'a final list naming an undeclared tier', read whether configengine.Set over gateslot's template accepts gates.webster set to a flow mapping {tiers: [7], scope: all}; internal/gateslot/doc.go:242 says a hub whose gate keys name an undeclared tier loads. If Set accepts it, state that the case writes it through setConfig. (2) For 'an absent gate.yaml', read which file GateConfig loads on a rig hub, and state the file the case removes so the load still refuses. A removal writes no content, which PATTERN-test-stand-ins allows. If either case cannot be met, name that subtest as the arbiter's fallback in the card, on a fixture of its own, and keep verifyGateConfig for it instead of listing it under **Delete:**. Unverified: how configengine.Set validates gates.<key>.tiers, and the gate config layers on a hub."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/15-engine-cut.md
    summary: "Card 15 step 3 names report_test.go's TestReport_RoundTrip and summary_test.go as tier0 tests that reach real git. Neither does: report_test.go's header says no git, only t.TempDir(), and summary_test.go calls only the Append* helpers over a temp directory."
    fix: "In card 15 step 3, delete the clause 'such as `report_test.go`'s `TestReport_RoundTrip` and `summary_test.go`'s' and keep the rule alone. A kept tier0 test that reaches real git, through a Geometry whose nil Git reads the repository or through a gitkit seed, moves to tier1 or into its family's flow."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/21-cli-cut.md
    summary: "Card 21 removes CLI stand-ins listed in the no-fake-other-modules study, such as statusFailingGit. It does not update the study's preamble outcome or its index entry (docs/research/README.md:619), which PATTERN-research-preamble requires; card 15's outcome line names only the engine's fakes."
    fix: "Add `docs/research/no-fake-other-modules.md` and `docs/research/README.md` to card 21's **Edit:** list. In step 7, extend the preamble's `outcome` and the index entry's line with the webstercli stand-ins the cut removed, beside card 15's engine line. This target change passes `lym loom validate-plan --overlay` together with F2's and F5's."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/21-cli-cut.md
    summary: "Card 21 step 4 gives 'a wiring_test.go test over seedGitRepositoryRoot' as a tier0 test that reaches real git. seedGitRepositoryRoot only creates a .git directory and runs no git (internal/webstercli/wiring_test.go:576-585)."
    fix: "In card 21 step 4, delete 'such as a `wiring_test.go` test over `seedGitRepositoryRoot`,' from the sentence on kept tier0 tests that reach real git, leaving the rule alone."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/16-cli-rig.md
    summary: "Card 21 adds the CLI rig and flow files to cmd/lym#cwdMutationSubjectFiles. Each entry there must drive its module through clihelp.ExecuteIn at an explicit cwd (cmd/lym/cwdmutation_test.go:1-4, :30). Card 16's cliRig.run executes through clihelp.Execute, which seeds no cwd."
    fix: "In card 16, have cliRig.run execute the verb with clihelp.ExecuteIn at the rig copy's pair code worktree instead of clihelp.Execute, so the entries card 21 adds hold the guard's stated reason."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/10-cli-outcome-rules.md
    summary: "Card 10's ValidateScopeFacts carries a 'batcher wired' fact, and ChooseValidateScope has a branch for its false state. The card's own premise rules that state out: every wiring sets c.batcher or fails first (internal/webstercli/wiring.go:144-146, 329-331)."
    fix: "In card 10, drop 'whether a batcher is wired' from ValidateScopeFacts, and the 'and a batcher' condition from ChooseValidateScope's whole-plan choice. scopedValidate keeps its ErrNilBatcher fail-loud wiring guard ahead of the core call, which then needs no batcher fact."
  - id: F13
    severity: LOW
    class: decision
    origin: focus
    location: _lym/plan/02-reset-rules.md
    summary: "Focus entries 3 and 4 were not driven to their end. The round did not read each rule-move card's named engine and CLI functions branch by branch against its facts and rows, nor each named test's cases against each card's row list. Focus entries 1 and 8 were driven only in part."
    fix: "Accept the gap for this round, or have the next round drive focus entries 3, 4, 1 and 8 in full. That means reading each function cards 2 to 10 edit against its card's facts and steps, each test those cards name against their row lists, and each test file of both packages against the rows and flow steps that hold its rules."
---

### [BLOCKING] Card 19's standalone and wrongly-entered-hub steps touch process-global state but are planned parallel
**Location:** `_lym/plan/19-cli-wiring-flow.md`
**Issue:** The steps fold `cli_integration_test.go`'s two pre-run tests.
Both set `XDG_STATE_HOME`, `LOCALAPPDATA` and, for the standalone case, `LYM_TRACE`, and clear the logger's durable sink dir.
Without the redirect, `standalonestate.Derive` writes into the operator's real state directory.
With it, `t.Setenv` panics under `t.Parallel`.
`PATTERN-test-speed` lets a test skip `t.Parallel` only when it touches process-global state, and these steps do.

### [MEDIUM] The subpath-anchored pre-run proof has no planned holder
**Location:** `_lym/plan/19-cli-wiring-flow.md`
**Issue:** `cmd/lym/pathrules_test.go:59` names the subpath-anchored `PersistentPreRunE` case in `verbs_test.go` as its proof.
Card 21 step 5 deletes that case's fixture, and step 7 rewords the comment to a holder no flow card plans.
The rig's template anchor is `.`, so card 19's nested `fabricSync` depths do not reach that case.

### [MEDIUM] Card 22 carries a research step and edits outside its targets
**Location:** `_lym/plan/22-builder-caps-and-figures.md`
**Issue:** Step 2 tells the run to find and move a tier0 test that reaches git if the figure is not 0.
That is a fact left to be found out while the card runs.
The move would edit test files card 22 does not target, after cards 15 and 21 have finished.

### [MEDIUM] Card 18's host-run steps need setup that neither rig nor card names
**Location:** `_lym/plan/18-cli-reset-flow.md`
**Issue:** Today's host-run test builds a tenter, approves it over the host git policy, replaces `HOME` and the state home, writes Master's transcript, and pushes second branches on both origins.
Card 16's rig provides none of these, and card 18 does not mention them.
Card 21 then deletes `newHostResetFixture`, which holds them.

### [MEDIUM] Card 15 does not target the file-length ratchet
**Location:** `_lym/plan/15-engine-cut.md`
**Issue:** Card 15 deletes production code nothing calls.
`cmd/lym/filelength_test.go:85` fails a listed file that shrinks below its entry.
`runlevel.go` and `recoverbatch.go` are listed, and card 15 does not target `cmd/lym#fileLengthRatchet`.

### [MEDIUM] Card 18 leaves the tented step's wiring order open
**Location:** `_lym/plan/18-cli-reset-flow.md`
**Issue:** The no-broker refusal fires when the CLI's runner is nil or not brokered.
Whether hub wiring under `tenting.InsideEnv` yields that runner is not settled.
Today's step wires first and then sets the env.

### [MEDIUM] Card 20 leaves the config-refusal cases to the run
**Location:** `_lym/plan/20-cli-verify-flow.md`
**Issue:** `GateConfigRefusalIsTheError` calls `verifyGateConfig(t, "exit 0", 7)` and writes the bytes of `gate.yaml`.
It also removes `gate.yaml` from a scratch repository.
Card 20 deletes `verifyGateConfig` as having no caller left, and keeps every expected value.
It leaves open whether `configengine.Set` and a removal on a rig hub reach the same refusals.

### [LOW] Card 15 cites tier0 tests that reach no git
**Location:** `_lym/plan/15-engine-cut.md`
**Issue:** `report_test.go` reads only a temp directory, and `summary_test.go`'s helpers append to `summary.md`.
Neither reaches git, so the examples send the coder to move tests that need no move.

### [LOW] Card 21 does not update the study's preamble and index for the CLI stand-ins
**Location:** `_lym/plan/21-cli-cut.md`
**Issue:** `PATTERN-research-preamble` has a change that acts on a study update its preamble and index entry.
Card 15's outcome covers the engine's fakes only.

### [LOW] Card 21 cites seedGitRepositoryRoot as reaching git
**Location:** `_lym/plan/21-cli-cut.md`
**Issue:** The helper only makes a `.git` directory, and its own comment says it runs no git.

### [LOW] The CLI rig drives verbs without ExecuteIn while card 21 lists its files under the ExecuteIn guard
**Location:** `_lym/plan/16-cli-rig.md`
**Issue:** The guard's subject set is the files migrated onto `clihelp.ExecuteIn`.
`cliRig.run` uses `clihelp.Execute`, so the new entries would state a false reason.

### [LOW] Card 10 keeps a core fact whose false state cannot occur
**Location:** `_lym/plan/10-cli-outcome-rules.md`
**Issue:** The batcher is always set once wiring succeeds, so a row for "no batcher" holds a state no input reaches.

### [LOW] Focus entries left undriven
**Location:** `_lym/plan/02-reset-rules.md`
**Issue:** The rule-move cards' branch-by-branch fidelity and their row lists against the named tests were not read in full this round.
The location names the first of those cards.

## Rejected

- Card 18's tented step setting process-global env while the flow is otherwise parallel: card 18 already makes the test serial and names the variables.
- That the rubric's "What a card deletes, empties or narrows" rule makes cards 15 and 21 list every deleted test in their Intent: the parent's entry 'Deletion goes by the redundancy report, one card per package' sets the per-package method. Its proof is the report run and the change description's per-file list (card 15 step 9, card 21 step 8). The decision binds over the rubric's per-test listing, so this is no finding.
- Card 20's moved parity test writing `outcome.yaml` by hand: D5 holds that moving an existing test onto the rig is no new use of its stand-ins, and the parity test is kept.
- Card 4 keeping suspect-path classification in `runplan`: `runplan.CheckSuspectPaths`, `RunEvidenceBases` and `CheckRecoveredSuspects` live in `internal/runplan/suspect.go`, a lower package, so Scope's Out list keeps them there.

## Focus departures

- "Cards 2-10 (rule moves): read each named engine and CLI function and settle whether the described facts and steps keep today's reads, their order, their error handling and the refusal words, including branches the card's account does not mention." The round confirmed only that every named function exists and traced guard reach for cards 2, 9 and 10. It did not read each function branch by branch; F13 records the gap.
- "Cards 2-10 (table rows): compare each card's list of rows and 'holds the rules of' claims against the tests it names, and settle whether any branch or critical case those tests prove is left with neither a row nor a flow step, especially wiring a hand-built row cannot reach." Not driven; F13 records it.
- "Cards 15 and 21 (the two cuts): read each test file of websterengine and webstercli whole and settle whether every rule a deletable test proves has a named core row (cards 1-10) or flow step (cards 12-14, 17-20)." The round read the CLI's `cli_integration_test.go`, `verify_integration_test.go`, `verify_parity_integration_test.go` and the host-reset fixture whole, plus the engine's `report_test.go` and `summary_test.go` headers. It did not read every test file; F2, F4, F7, F8 and F10 come from what it read. The second half of the entry, on how the deletion rule applies, is settled under Rejected.
- "D3 and D4 across cards 11-22: for each fixture builder, fake and tier0 git read in the two packages today, settle which card removes, keeps or moves it, and whether any keep-list in card 15 or 21 contradicts another card's claim." Driven for the CLI's host-reset, verify and pre-run fixtures and the engine's tier0 git reads. It was not driven for every engine fixture builder.
