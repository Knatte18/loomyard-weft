---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/settings.go#settingsDoc
    summary: Rank 9 ships includeGitInstructions false without the one-launch check the amended entry requires before relying on an untested mechanism, and rank 3 was left out with that same check never made
    fix: "This needs the run's parent, since no task session can start a Claude session to check a mechanism. The entry says: \"check it in one launch before relying on it; a cut whose mechanism does not work is left out and named in the change description\". The change description's Design decisions say rank 9 \"relies on Claude Code's documentation alone\" and rank 3 \"no session could be launched here to check it\". There are two choices. (a) The parent has one launch made that checks both mechanisms: whether includeGitInstructions false drops the git status block, and whether a permissions.deny entry such as Agent(Explore) drops that type from the agent listing. The change description then names the outcome, and rank 3 is made or left out by it. (b) Leave rank 9 out until such a launch: remove the IncludeGitInstructions field and its comment from settingsDoc in internal/shuttleengine/claudeengine/settings.go, the paragraph in doc.go, the assertion and doc line in settings_test.go (TestPrepare_AdvisorAndContextCapReachSettings), and the key from testdata/settings-golden.json. Then name rank 9 beside rank 3 as waiting on the launch, in _lym/landing/summary.md and in the outcome of both docs/research/tokens/setup-context-2026-12-09/report.md and docs/research/README.md."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: docs/research/tokens/setup-context-2026-12-09/report.md:13
    summary: Rank 11 is among the ranks the amended entry asks to make, yet no change makes it, and no ruling records the omission
    fix: "This needs the run's parent. The entry asks for \"ranks 2, 3, 4 and 6 to 12\", described as lying in lym's hands. The writer left rank 11 out because the nicknames text is a repository-layer heddle entry, hub data rather than repository code, and the board session also reads it (summary.md, Design decisions). A task session cannot move a hub's heddle entry. There are two choices. (a) The parent or operator moves the nicknames entry off the agents-file target for run worktrees, through lym heddle set on the hub, outside this diff. (b) The parent rules rank 11 out. Either way, the outcome text in report.md and docs/research/README.md stays as written or is updated to match the call."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/stencils/loom/loom-rubric-code-review-brief.md
    summary: The brief rubric drops the review range and the Rulings rule, so the Code-Bouncer seed no longer learns which commits it is focusing on, and the seed and judge may promote a finding a ruling settled
    fix: "The seed's other inputs are the decision record and the plan directory (bouncer-template-seed.md). Its only route to the review base is the rubric's review_base marker (shedadapters/bouncer.go rubricNotes, rubric.go ReadRubric). The brief carries no review_base marker, so the seed now has to guess the diff it names in focus entries. Add two lines to loom-rubric-code-review-brief.md under its opening paragraph. First, the range: \"The review covers `git diff {{.review_base}}..HEAD`; a merge from the parent is read through `git show --remerge-diff`.\" Second, the Rulings rule copied from the full rubric: \"A finding a ruling in the record's `## Rulings` section settles is not raised again unless the diff changed the code the ruling names.\" Update the brief's banner comment, which says its one top-level marker is the amendment note, to name review_base too. In contracts/stencils/rubric_test.go TestLoomRubrics, change the carriesBase condition from tt.name == \"loom-rubric-code-review\" to cover both code-review rubrics. ReadRubric already fills review_base for every rubric. It is unverified here that rubricMarkerAllowlist holds review_base: the full rubric carries that marker and passes the allowlist check, which implies it does."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/darnwiring.go#wireDarn
    summary: The darn table build now reads the board for the entry's labels, so a failed board read halts Preflight with the way forward "fix the config or model spec it names", which fixes nothing about a board read
    fix: "In wireDarn's darnTable closure, end the error the entryLabels read returns with its own trailing way-forward clause, as contracts/specs/refusal-spec.md defines. For example: \"the darn writer's prompt needs the entry's labels: %w; way forward: check that `lym board get <slug>` reads the run's entry, then re-step\". Then make preflightTableError leave an error that already carries a way forward as it is, the way it already treats *stencilstore.NewerBoardCopyError. For instance, give the labels error a typed wrapper and test for it with errors.As in preflightTableError. It is unverified that `lym board get` is allowed in the receiving agent's settings, since its settings file was not read."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/darnwiring.go#wireDarn
    summary: Preflight's stencils check builds the table with ExpectationSealed false, and BugEntry false on most entries, so a missing fragment or one newer than the binary surfaces only at the Darn-Write spawn, against wireDarn's doc promise that such a stencil halts the run at Preflight
    fix: "In c.env.PreflightStencils, after the table's CheckMarkers, read both conditional fragments through stencilstore.Read(stencilsDir, name) and return preflightTableError(err) on failure. The fragments are darn-fragment-sealed-expectation and darn-fragment-bug-entry. To give darnwiring one source for the names, export them from internal/darnengine as a slice, for example ConditionalPassageStencils, built from sealedExpectationStencil and bugEntryStencil. Never hard-code the names in loomcli."
  - id: F6
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: contracts/stencils/pattern/pattern-directive-judge.md
    summary: Rank 4 names code-bouncer-judge alone, but the one RoleJudge directive also drops the inlined PATTERN index from the Plan, Discussion and Harden Bouncer judges, a reach the answer key does not license
    fix: "This is a choice the author must make. (a) The parent rules the wider reach in, as the change description's Design decisions already argue. (b) Keep the overview for every judge but the Code-Bouncer's. Give internal/pattern a new role, such as RoleCodeJudge, with its own stencil carrying the pointer form. Restore pattern-directive-judge.md to its inlined form at the merge base. Have the Code-Bouncer row's judge pass ask for the new role, which needs a per-row choice in shedadapters' Bouncer config that this review did not trace."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/parentdirective/parentdirective_test.go#TestAsk_LeavesOutOnlyTheRunParentBlock
    summary: The new test derives Ask's expected text from Directive's output, and the two share render, so the head-equality check is tautological; its other assertions repeat existing Directive tests for a sibling entry point
    fix: "Delete the strings.Cut head-equality assertion in TestAsk_LeavesOutOnlyTheRunParentBlock. Keep the independent checks: the literal run-parent line present in Directive's text and absent from Ask's, the parent name, banLine, and no unfilled marker. Better, add Ask as a row of TestDirective_InteractiveOmitsOnlyBan's pattern rather than a new top-level test. It is unverified that the test still fails once the code it covers is broken."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/settings_test.go#TestPrepare_AdvisorAndContextCapReachSettings
    summary: The added includeGitInstructions assertion repeats what the settings golden test already pins in all 16 combinations, and it widens a test whose testtiming keep note names only the advisor and the context cap
    fix: "Remove the includeGitInstructions assertion and the doc line \"Every spec's settings.json sets includeGitInstructions to false.\" from TestPrepare_AdvisorAndContextCapReachSettings. testdata/settings-golden.json already carries the key in every combination. It is unverified that the golden test still fails once the field is dropped from settingsDoc, though the structural compare showed the key in all 16 entries."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/parentdirective/parentdirective.go#HandBack
    summary: The HandBack doc comment still says a role whose verdict file is its only channel, where the diff renamed the phrase to output file in the stencil banner and doc.go
    fix: "In the HandBack doc comment, change \"a role whose verdict file is its only channel\" to \"a role whose output file is its only channel\"."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/hubfixture_helper_test.go#hubLocation
    summary: The hubLocation doc comment lists what the hub is seeded with but not the board config the diff now seeds
    fix: "In the hubLocation doc comment, add the board config to the sentence on what the hub is seeded with, for example: \"Its hub is seeded with the loom, motif and arras repo defaults, the board config, and the hub-wide landing.yaml in the board directory.\""
---

### [BLOCKING] Rank 9 ships without the launch check the entry requires, and rank 3 was never checked

**Location:** `internal/shuttleengine/claudeengine/settings.go#settingsDoc`

**Issue:** The amended entry names rank 9 (`includeGitInstructions: false`) and rank 3 (`permissions.deny` per agent type) as untested mechanisms, to be checked in one launch before the run relies on them.
The change description says rank 9 relies on Claude Code's documentation alone and that rank 3 is left out because no session could be launched.
So rank 9 ships unchecked, and the two ranks are handled in opposite ways for the same missing launch.
A task session cannot start the launch, so the call is the parent's.

### [MEDIUM] Rank 11 is left out without a ruling

**Location:** `docs/research/tokens/setup-context-2026-12-09/report.md:13`

**Issue:** The entry asks for ranks 2, 3, 4 and 6 to 12.
No change makes rank 11.
The writer's reason is that the nicknames text is a hub heddle entry outside this repository's code.
That reason may hold, but it is a deviation from the entry that only the parent can accept or close through heddle.

### [MEDIUM] The brief rubric loses the review range and the Rulings rule

**Location:** `contracts/stencils/loom/loom-rubric-code-review-brief.md`

**Issue:** The brief keeps what the entry asks for: the finding classes and a one-line list of the dimensions.
It also drops the review range, the full rubric's `git diff {{.review_base}}..HEAD`.
That marker is the seed's only route to the merge base, so a seed writing focus entries about the diff now guesses which commits it covers.
The brief also drops the rule that a finding a ruling settles is not raised again, a rule the seed and the judge need before promoting a concrete instance.

### [LOW] A board read failure in the darn table gets the wrong way forward at Preflight

**Location:** `internal/loomcli/darnwiring.go#wireDarn`

**Issue:** The table build now opens the board for the entry's labels, and Preflight builds that table.
`preflightTableError` appends "fix the config or model spec it names" to every build error, the new board read failure included, and that way forward fixes nothing about a board read.
Before the diff, the table read no board.

### [LOW] Preflight no longer checks the conditional darn fragments

**Location:** `internal/loomcli/darnwiring.go#wireDarn`

**Issue:** At Preflight, Drift-Expect has not run, so `ExpectationSealed` is false, and `BugEntry` is false unless the entry is labelled `bug`.
`conditionalPassage` then reads neither fragment.
A missing fragment, or one newer than the binary, surfaces only at the Darn-Write spawn.
That contradicts `wireDarn`'s doc promise that a newer stencil halts the run at Preflight.

### [LOW] The judge directive's cut reaches every Bouncer judge, not only the Code-Bouncer's

**Location:** `contracts/stencils/pattern/pattern-directive-judge.md`

**Issue:** The study's rank 4 names `code-bouncer-judge`.
`RoleJudge` is one directive for every perch, so the Plan, Discussion and Harden judges also lose the inlined index.
The change description names this as a design decision, but the answer key does not license it.

### [LOW] TestAsk derives its expectation from the code under test

**Location:** `internal/parentdirective/parentdirective_test.go#TestAsk_LeavesOutOnlyTheRunParentBlock`

**Issue:** `head+"\n" != asked` takes Ask's expected text from Directive, and Directive shares `render` with Ask.
The literal-line checks in the same test already pin the behaviour without the derived comparison.

### [LOW] includeGitInstructions is asserted twice

**Location:** `internal/shuttleengine/claudeengine/settings_test.go#TestPrepare_AdvisorAndContextCapReachSettings`

**Issue:** The settings golden test already carries the key in all 16 combinations.
The new assertion repeats that coverage in a test whose stated scope is the advisor and the context cap.

### [NIT] HandBack's doc comment keeps "verdict file"

**Location:** `internal/parentdirective/parentdirective.go#HandBack`

**Issue:** The diff renamed the phrase to "output file" in `parent-directive-handback.md` and `doc.go`, but not in the function's own doc comment.

### [NIT] hubLocation's doc comment omits the board config

**Location:** `internal/loomcli/hubfixture_helper_test.go#hubLocation`

**Issue:** The doc comment lists the configs the hub is seeded with, and the diff adds the board config without naming it there.

## Rejected

- code-scope F2 (rank 3 never checked) is merged into F1, which covers both ranks' launch check as one gap in method.
- code-tests' note that the loomcli label and expectation wiring has no test is no finding: the red-first and drift gates read the label and the file themselves, so a missing passage lands no wrong code.
- The hand-assembled `hubLocation` fixture predates the diff, which only seeds one more file into it; no new hand-assembled hub is introduced, so `PATTERN-test-isolation`'s hub-fixture rule is not newly broken.
- The brief rubric's two `Do not flag` and dimension lists match the full rubric's heads one for one; no dimension is missing.
- The HandBack roles (Bouncer seed, judge and verify, gate fixer, fix review, conflict) carry no stencil step that posts to their parent, and the judge's parent ask is sent by Go; the hand-back form strands none of them.
- The settings golden changes only by the added key, in all 16 combinations; opened sessions use `openSettingsDoc` and are untouched.
