---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    location: _lym/plan/12-planglyph-two-flows.md
    summary: The typed-caller-coverage leg leaves out the slotted-load and loadEnv subtests of TestGlyphChain_CallerCoverageTyped, so their rules lose their only test with no destination or reason.
    fix: "In card 12's leg list, extend the typed caller coverage bullet. It keeps the two slotted-index subtests (glyphchain_integration_test.go:540-628): the plan gate's ValidateFormat, and whole-plan Validate, each waiting for a held gateslot slot, writing a wait record at typesLoadSite and answering as the unslotted load. It also keeps the subtest that loadEnv keeps -mod=readonly and appends the pool's tier0 parallel with GOPROXY=off (:630-646), all as steps of the leg over a copyChainFixture copy. Add each to the ledger line for TestGlyphChain_CallerCoverageTyped. Unverified: that each kept step still fails once its code is broken."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: consistency
    location: _lym/plan/27-burlerengine-rig.md
    summary: Card 27 moves fix_test.go's helpers so card 29 can delete the file whole, but it omits fixInstructionFiles, which engine_test.go:101 calls, so the package fails to build at card 29.
    fix: "In card 27's bullet of review fixtures moved into rig_helper_test.go, add fixInstructionFiles (fix_test.go:67) beside newFixCase and gateOf."
    origin: lens:affected-set
  - id: F3
    severity: MEDIUM
    class: design
    location: _lym/plan/15-planparser-findings-table.md
    summary: "The row rule (one firing row per check ID, more only for a case that broke before or guards a record) drops the negative cases the deleted tests assert, such as TestValidate_RenamePairShape's want-0 shapes. The golden zero-findings flow reaches none of these shapes."
    fix: "In card 15's row rule, add: a deleted test's case that asserts a check stays silent for an accepted input the golden plan does not hold, such as the want-0 rename shapes of TestValidate_RenamePairShape (validate_test.go:719-795), becomes a row asserting zero findings of that check. Also state that a second input reaching a different branch of one check gets its own row. Revise the 1-second estimate for the added rows."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: scope
    location: _lym/plan/08-loomcli-parentpush-lower-answers.md
    summary: Card 8 extends the lower-package drop to TestAwait_AheadAwaitMergesAndSettlesOverARealHub and TestLocalLanding_FlowOverOneHub (loomshed and landingshed row choices), which D5's list of lower-package answers does not name. It also leaves which assertions go to a rule that names none.
    fix: "Remove the paragraph on TestAwait_AheadAwaitMergesAndSettlesOverARealHub and TestLocalLanding_FlowOverOneHub from card 8, and drop them from its Edit targets. D2 says only that nothing moves for those rows, and D5 lists runpusher and orchcli, not loomshed or landingshed, as loomcli's lower-package answers. If the cut should reach them, it needs a decision-record entry first."
    origin: handler
  - id: F5
    severity: MEDIUM
    class: design
    location: _lym/plan/12-planglyph-two-flows.md
    summary: The real-git flow runs every leg serially over one work tree, including the typed caller coverage cases and the shape rows that today run in parallel, each on its own copy. This raises the package's tier1 wall time against D4's bound that no flow raises a package's cost baseline.
    fix: "In card 12, let the legs that need no shared git work tree keep t.Parallel() on their own copy, as today: the typed caller coverage cases over copyChainFixture and the slotted-load steps. Only the legs that check out branches of the one repository run serially. State the expected effect on the package's tier1 time next to the git-call claim."
    origin: handler
  - id: F6
    severity: LOW
    class: design
    location: _lym/plan/07-loomcli-badreed-steps.md
    summary: The stencil-pin step inherits a pins file that earlier steps' first seeds wrote, and writeStencilPins only logs a failed write, so its assertion can pass on leftover pins and not on its own first seed's write.
    fix: "In card 7's stencil-pin step, also remove the run's stencil-pins file before the first lym loom step. Unverified: the shedrun helper's name for that path, which the guard-reach fork gave as shedrun.StencilPinsFile. After the first entry, assert that the pins exist and equal stencilstore.Pins over the hub's stencils directory taken before the edit, and that they still equal it after the second entry."
    origin: lens:guard-reach
  - id: F7
    severity: LOW
    class: scope
    location: _lym/plan/12-planglyph-two-flows.md
    summary: The EncloseAt leg lists three of TestEncloseAt's four subtests and drops "an unknown revision is quarry unavailable" with no destination or reason.
    fix: "In card 12's EncloseAt leg, add the unknown-revision case asserting errors.Is(err, ErrQuarryUnavailable), or name TestGitQueryError's quarry-alone row as its home in the ledger line."
    origin: handler
  - id: F8
    severity: LOW
    class: consistency
    location: _lym/plan/00-overview.md
    summary: The aggregate-goal decision says card 28 removes the outcome rows card 29 drops, but card 28 removes no test; card 29 deletes review_test.go and fix_test.go whole.
    fix: "In 00-overview.md's aggregate-goal bullet for burlerengine, replace 'card 28 adds its table and removes the outcome rows card 29 drops' with 'card 28 adds its table; card 29 removes the outcome tables whose rows TestConcludeHalf holds'. Unverified: whether the gate admits an edit to that section, since the write surface lets a fix edit only the Card Index. If it refuses the edit, the finding needs a fresh run."
    origin: handler
  - id: F9
    severity: LOW
    class: consistency
    location: _lym/plan/21-loomrecipe-shed-flows.md
    summary: Card 21 says reviewbudget_test.go's helpers moved to the rig, but card 18 moves only setBudgets and budgetsOf; assertReviewBudget and builtProducer have no home.
    fix: In card 21, state that assertReviewBudget and builtProducer move into escalation_test.go when the escalation flow's budget rows use them, and are deleted otherwise.
    origin: lens:affected-set
  - id: F10
    severity: LOW
    class: consistency
    location: _lym/plan/19-loomrecipe-variants-table.md
    summary: Card 19 deletes blockrecipes_test.go whole, but its helpers withCurrentSettingNames and renameSettingRefs, which the block rows need to read the testdata as TestTapestryBlocks does, are placed by no card.
    fix: In card 19, state that withCurrentSettingNames and renameSettingRefs move into recipe_test.go with the block rows.
    origin: lens:affected-set
  - id: F11
    severity: LOW
    class: consistency
    location: _lym/plan/31-burlerengine-records-table.md
    summary: Card 31 says the keep marker at parentreview_test.go:585 goes with its test, but that marker sits on the kept TestParentCopyPath, and its reason names the settle test that card 31 folds away.
    fix: "In card 31, replace the sentence on the parentreview_test.go:585 marker with: the marker stays on TestParentCopyPath, and its reason names TestParentAskAndAssistRecordMoves' settle rows in place of the settle test."
    origin: lens:affected-set
  - id: F12
    severity: LOW
    class: consistency
    location: _lym/plan/28-burlerengine-conclusion-rule.md
    summary: TestConcludeHalf is a tier0 table with no file named, so the card leaves open which file holds it and its tier.
    fix: In card 28, name the file, a new untagged conclude_test.go in package burlerengine, with TestConcludeHalf opening with tiergate.Require(t, 0).
    origin: lens:repo-invariants
---

### [BLOCKING] Typed caller coverage leg drops the slotted-load and loadEnv subtests

**Location:** `_lym/plan/12-planglyph-two-flows.md`

**Issue:** `TestGlyphChain_CallerCoverageTyped` (`internal/planglyph/glyphchain_integration_test.go:305-647`) holds more than the caller-uncovered and delete-before-reference cases.
It also holds two subtests in which a slotted index's types load waits for a held `gateslot` slot, records its wait at `typesLoadSite` and answers as the unslotted load.
A third subtest pins `goListLoader.loadEnv`'s `GOFLAGS` and `GOPROXY=off`.
Card 12's leg names only caller-uncovered and delete-before-reference, and the card deletes the test.
D4 says the flow "keeps each leg the five glyphchain tests drive today", and D1 requires that every rule keeps a test, so the slot-wait rule loses its only test with no ledger reason.

### [MEDIUM] fixInstructionFiles is left behind when fix_test.go goes

**Location:** `_lym/plan/27-burlerengine-rig.md`

**Issue:** `fix_test.go:67` defines `fixInstructionFiles`, and `engine_test.go:101` calls it.
Card 27 moves `newFixCase` and `gateOf` "so the engine-flow card can delete `review_test.go` and `fix_test.go` whole", but leaves this helper out.
Card 29 then deletes `fix_test.go`, and the package no longer builds.

### [MEDIUM] Findings table drops the negative cases

**Location:** `_lym/plan/15-planparser-findings-table.md`

**Issue:** `TestValidate_RenamePairShape` asserts `countFor(...) = 0` for several accepted shapes (`validate_test.go:719-795`), and the golden zero-findings plan holds none of them.
The card's rule keeps one firing row per check ID, more only for a case that broke before or guards a record, and drops "a second input reaching the same branch".
The exemptions are lost, which goes against D1's every-rule-tested goal.

### [MEDIUM] Card 8 drops loomshed and landingshed assertions without a license

**Location:** `_lym/plan/08-loomcli-parentpush-lower-answers.md`

**Issue:** D5's list of lower-package answers for `loomcli` names `runpusher`'s settle rules and `orchcli`'s stamp format only.
D2 says of the Ahead-Await and local-landing rows only that nothing moves.
Card 8 also cuts `TestAwait_AheadAwaitMergesAndSettlesOverARealHub` and `TestLocalLanding_FlowOverOneHub`.
Its rule, to drop "each assertion of which row ... chooses", names none, so the coder decides at code time which assertions of a `tier1` flow go.

### [MEDIUM] One serial flow raises planglyph's tier1 time

**Location:** `_lym/plan/12-planglyph-two-flows.md`

**Issue:** Today the shape rows (`glyphchain_integration_test.go:97-140`), the redundant-package cases (:246-248) and the typed caller coverage cases (:477-479) each run `t.Parallel()` on their own repository or copy.
Card 12 makes every leg serial over one work tree, the typed caller coverage leg included, though that leg runs no git, by the card's own account.
Serial `go list` loads add wall time against D4's bound.

### [LOW] Stencil-pin step can pass on leftover pins

**Location:** `_lym/plan/07-loomcli-badreed-steps.md`

**Issue:** Earlier steps of `TestLoomVerbsOverABadReedPair` seed the status file on a first start, and that writes pins (`sharedbootstrap.go:170-176`).
`dropStatus` removes only the status file, and a failed pins write only logs.
The step therefore cannot show that its own first seed wrote the pins.

### [LOW] EncloseAt's unknown-revision subtest has no home

**Location:** `_lym/plan/12-planglyph-two-flows.md`

**Issue:** `encloseat_integration_test.go:54` holds "an unknown revision is quarry unavailable", and the card's leg list leaves it out without a reason.

### [LOW] Overview misstates card 28's cut

**Location:** `_lym/plan/00-overview.md`

**Issue:** The aggregate-goal decision says card 28 "removes the outcome rows card 29 drops".
Card 28 has no Delete target and removes no test; card 29 deletes both outcome tables' files.

### [LOW] reviewbudget_test.go helpers unplaced

**Location:** `_lym/plan/21-loomrecipe-shed-flows.md`

**Issue:** `assertReviewBudget` and `builtProducer` live only in `reviewbudget_test.go`, and card 18 does not move them, contrary to card 21's claim.

### [LOW] blockrecipes_test.go helpers unplaced

**Location:** `_lym/plan/19-loomrecipe-variants-table.md`

**Issue:** `withCurrentSettingNames` and `renameSettingRefs` are used only in `blockrecipes_test.go`, which card 19 deletes whole while its block rows still need them.

### [LOW] Wrong owner for the parentreview keep marker

**Location:** `_lym/plan/31-burlerengine-records-table.md`

**Issue:** The marker at `parentreview_test.go:585` belongs to `TestParentCopyPath`, which stays, and its reason names the settle test that card 31 folds away.

### [LOW] TestConcludeHalf has no file

**Location:** `_lym/plan/28-burlerengine-conclusion-rule.md`

**Issue:** Card 11 names `repo_test.go` for its table, but card 28 names no file or tier tag for `TestConcludeHalf`.

## Rejected

- The guard-reach fork's other guard verdicts all read as reachable, so they raise no finding.
- Card 14 rewires `TestSetApproved` and `TestRewriteRefs_*`, which card 16 then deletes: this is churn, but no defect, as the repo-invariants fork also judged.
- `loom-landing.md:228` names `failingOps`, a stale name at base that no card causes, so it is outside this plan's scope.

## Focus departures

- "Overview 'aggregate goal' against the cards ... Does each named card's Intent carry its budget": checked only for cards 28 and 29 (F8). I did not measure whether each card's minimum line budget is reachable against the current file sizes.
- "Report-driven deletion cards ... do the keep lists cover every export, named test and guard that D5 keeps?": the guard and named-test lists were checked through the affected-set fork's allowlist sweep. The list of exports other packages' tests call, such as through `plankit` or `shedfake`, was not enumerated.
- "Deleted and emptied test files ... read each affected file whole": I read the test and helper lists of each deleted file and the bodies of the planglyph, loomcli tier1 and burlerengine conclusion files. The bodies of the loomrecipe, loomengine and planparser files were not read whole.
