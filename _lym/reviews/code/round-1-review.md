---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomshed/verifygate.go:249
    summary: "The guard pass runs after the verify gate and leaves the unrun-tests record as it is, so Describe is told that tests a later verify call ran and passed were not run, which the goal rules out."
    fix: "Make a passing guard run take the tests it ran off the record. (1) In internal/gateslot/unruntests.go, which owns the line's prefix, add a pure function that takes the recorded lines and a run's log and returns the lines without the tests the log shows as passed. A test counts when a column-0 `--- PASS: <name> ` line stands in the block closed by an `ok  \\t<import path>` line whose import path ends in the recorded line's directory, so a test of the same name in another package is not dropped. Remove the name from the list before `; way forward: ` and from the `-run '^(A|B)$'` filter after it when there is one, and drop a line with no name left. Have internal/gatecli/cardtiers.go:202 and this function share the line's fixed words through constants there. (2) In internal/verifytree/unruntests.go add DropRunTests(dir, logPath), which reads the record and the log, applies that function and writes back or removes the file. (3) In NewVerifyGate's StatusPassed branch, call it when recordsUnrun is false; the only production caller that passes false is resolveGuardsGate. Never replace the record there: a call of scope marked names no unrun tests, so a replacement would drop tests that are still unrun. (4) Rewrite the comments that state the old behaviour: internal/shedrecipe/entries_gatefixer.go:190, NewVerifyGate's doc comment on recordsUnrun, and the unrun-tests paragraph of internal/verifytree/doc.go. (5) Extend the existing subtest `records the changed tests a passing command names as left unrun, and clears them on a pass naming none` in internal/loomshed/verifygate_integration_test.go: with a recorded line naming two tests, a gate built with recordsUnrun false whose command echoes a pass of one leaves the other alone on the list. Unverified: that every counter and the farm print passing tests as column-0 `--- PASS` lines; .lym/verify/verify-2.log, a farm run, does."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/retro/retro-20261223-153109/report.md:7
    summary: "The diff carries out proposal 2 of this study, but the report's preamble and its index entry still say nothing has acted on it, which breaks PATTERN-research-preamble."
    fix: "Keep `status: open`, since the diff acts on none of the other five proposals. In docs/research/retro/retro-20261223-153109/report.md replace the outcome text `open; nothing has yet acted on the study.` with one that opens with `open;` and says proposal 2 is done: Code-Review no longer reviews the change description's text, and Describe is told the changed tests left unrun (`code-review-skips-description`). In docs/research/README.md:489 change the entry's `Outcome:` line to say the same, also opening with `open;`. Leave the rest of the report as it is."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/weaverengine/verify.go:219
    summary: "Weaver's passing verify clears the record even though its call never names unrun tests, so a changed test that is still unrun drops off the list after a rework."
    fix: "In passedVerify, replace the record only when the pass's log names unrun tests; otherwise take off only the tests the log shows as passed, through the DropRunTests function F1 adds. The weave key has scope all or diff, and internal/gatecli/cardtiers.go:172 returns no lines for either, so an empty answer there means not reported and never none unrun. Rewrite passedVerify's comment and the sentence in internal/weaverengine/doc.go:64 to say this. The assertion this diff added to `VerifyThatPassesOnRerunIsDoneWithFlakyIdentitiesAndNoFixer` in internal/weaverengine/run_test.go expects the list gone after a pass with no log, so change it as F6 describes. Known limit to state in the comment: a test that ran only in a tier skipped as already green is not in the log, so it stays listed."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/landing/landing-template-describe-review.md:40
    summary: "The Describe reviewer is not given the unrun-tests list, so it cannot see that a listed test is missing, and its check 2 can report a correct not-run line as a claim with no source."
    fix: "Add the list to the reviewer's `## What to read` section with the marker `{{.unrun_tests}}`, saying it names the changed tests the latest verify call did not run and that `none` proves nothing. Add one check to `## What to check`: a listed test the diff still adds or edits that the description does not name as not run. Say in check 2 that this list is a source for a not-run line. No Go change is needed to fill the marker: DescribeTable already puts unrun_tests in the table's values, which internal/seatengine/table.go:206 shares with every seat. Do not copy the writer's paragraph word for word, since contracts/stencils/jobtexts_test.go fails on long lines two texts share."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/loomcli/describewiring.go:52
    summary: "No test fails if describeTable stops reading the record or stops passing it on; the diff deleted the one subtest that covered a consumer reading the record."
    fix: "Extend the pair-hub wiring flow, not a new top-level test: add a step to TestWiring_SeamsReadConfigAndRecordsOverAPairHub in internal/loomcli/wiringfamily_pairhub_test.go, or an assertion in one of its existing steps that has called wire(). Write a log naming one unrun test, record it with verifytree.RecordUnrunTests in verifytree.Dir(location.AnchorPath()), call c.env.DescribeTable() and assert that the returned table's Values[\"unrun_tests\"] is that line. Unverified: that the pair hub fixture satisfies every other read of describeTable, namely landingBranches, the merge base and the drift verdict; when one refuses, set up what it names. Also unverified: that the test fails once the UnrunTests field is removed from the DescribeInputs literal, which the red check must show."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: internal/weaverengine/run_test.go:889
    summary: "The new Weaver assertion passes even if passedVerify ignores the log and always clears the record, since the scripted pass carries no log."
    fix: "In internal/weaverengine/run_fixture_test.go let scriptedVerify.run write its log file and set res.Log also for a script with status StatusPassed and a rawLog. In the flaky-rerun subtest of run_test.go add a second verifyScript with status StatusPassed and a rawLog holding a line for another unrun test, and assert that ReadUnrunTests returns that line in place of the earlier one. This holds both with and without F3. Unverified: that the assertion fails once passedVerify's RecordUnrunTests call is given an empty path, which the red check must show."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/landing/landing-template-describe-review.md:45
    summary: "The diff takes the change description out of the rubric's bullet on a measurement that skips the changed path, which the goal did not ask for, and no other text checks that for a description."
    fix: "Keep the rubric's narrowed bullet, since its own Do not flag list now bars findings on the description's text. Move the lost check to the Describe reviewer: add to check 2 of landing-template-describe-review.md that a figure offered as evidence about changed code is reported when nothing shows its command reached that code, or when it was read from a cached or saved record in place of the work it times."
---

# Code-Review round 1

The rubric cut, the brief form, the wiring move and the Describe prompt are sound.
The central condition of the goal is not met yet: the list Describe reads can name a test that a later verify call ran.
This run's own record shows it.

### [BLOCKING] The guard pass leaves tests it ran on the unrun list

**Location:** `internal/loomshed/verifygate.go:249`

**Issue:** The goal says "a test a later verify call ran is not on it."
Darn-Write's guard pass runs each time its verify gate passes, and Weave runs the same call once its implementer is done.
`resolveGuardsGate` (`internal/shedrecipe/entries_gatefixer.go:191`) builds it with `recordsUnrun` false, so the record stays as the earlier call left it.

This branch shows the result:

- `.lym/verify/verify-1.log:20853`, the `darn-write` call, names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` as not run.
- `.lym/verify/verify-2.log:145`, the later `darn-guards` call, shows that test passing. `verified-tree.yaml` holds both calls on tree `68579d0e` and commit `ea9e0111d`.
- `.lym/verify/unrun-tests.txt` still names the test.

The test is marked `//lym:only darn-guards finalize`, so the `darn-write` key can never run it.
Every darn run that edits such a guard test and needs no fix round would land a description with a false "not run" line.
All three lenses found this; one rated it MEDIUM.
It is BLOCKING because it breaks a condition the goal states in words.

### [BLOCKING] The study this change acts on still says nothing has acted on it

**Location:** `docs/research/retro/retro-20261223-153109/report.md:7`

**Issue:** `PATTERN-research-preamble` says that a change that acts on a study updates the report's preamble and its index entry in the same change.
The board entry names proposal 2 of this report as its source.
The diff touches neither the report nor `docs/research/README.md:488-489`, and both still read "open; nothing has yet acted on the study."
The constraints section makes every violation of a listed entry BLOCKING.

### [MEDIUM] Weaver's pass clears tests that are still unrun

**Location:** `internal/weaverengine/verify.go:219`

**Issue:** `unrunEditedTestLines` returns nothing unless the scope read the change's files, which only a `--card` scope and a key of scope `own` do.
The `weave` key has scope `all` or `diff`, so its log never names an unrun test.

Take a record that lists a tier2 `TestLate`, and a rework whose `weave` call runs lower tiers only.
The call passes without running `TestLate`, and `passedVerify` removes the record.
When the review then needs no fix round, Describe is told `none` and the landed description leaves the test out.

The change description states part of this, and the prompt warns about `none`.
The loss is still avoidable, since the record held the name before the pass.

### [MEDIUM] The Describe reviewer does not get the list

**Location:** `contracts/stencils/landing/landing-template-describe-review.md:40`

**Issue:** The rubric bullet the diff drops was the only check that a description names the unrun tests.
Nothing replaces it: the Describe reviewer's sources and its four checks name no such list.
Its check 2 also reports claims that the diff, the run records and the figures do not bear out.
A correct "not run" line has no source the reviewer can read, so it may be reported, and the writer may then remove it.

### [MEDIUM] Nothing tests that the record reaches Describe

**Location:** `internal/loomcli/describewiring.go:52`

**Issue:** The diff deletes `FillsTheUnrunTestsNote`, which showed a consumer reading the record from the verify directory.
Its replacement in `describe_test.go` sets `DescribeInputs.UnrunTests` by hand.
No test under `internal/loomcli` names `describeTable` or calls `Env.DescribeTable`, so removing the read or the field would pass every test.
This is the behaviour that broke before: the retro found the names missing from four landed descriptions.

### [LOW] The Weaver assertion does not cover reading the log

**Location:** `internal/weaverengine/run_test.go:889`

**Issue:** `scriptedVerify.run` returns a pass with an empty `Log`.
`RecordUnrunTests` with an empty path always removes the record, so the assertion holds even if `passedVerify` never looks at the log.

### [LOW] One check on a description's figures is lost

**Location:** `contracts/stencils/landing/landing-template-describe-review.md:45`

**Issue:** The goal names three bullets to drop, and the diff also narrows two others to commit messages.
The narrowing fits the goal's aim, and the check on claims of improvement survives in the final-summary spec and the Describe reviewer's check 2.
The check that a figure's command reached the changed code has no counterpart there.

## Focus answers

- **Calls between the first write and Describe.**
  The writer's and fix rounds' gates replace the record, clear it on an empty tree-scoped command and leave it on a skip, all correctly.
  A run of failed tests alone is followed by the full command, which records.
  The red-first call runs tests on the merge base's code, so it should not touch the record.
  Weaver's batch gates come before the plan-level verify.
  The guard pass (F1) and Weaver's plan-level verify (F3) are the two that go wrong.
  Landing and PR-Review verifies run after Describe on the forward path.
- **`passedVerify`.**
  Both pass returns of `verifyOnce` go through it, and so does the pass after a parent merge.
  A rerun's pass that the run drops for budget findings records nothing, which is right.
- **Staleness.**
  The record is not tied to a tree or generation, so a skip keeps the earlier list, which is sound on an unchanged tree.
  The prompt's "Leave out a test the diff no longer adds or edits" covers a test an earlier generation had.
- **The prompt's instructions together.**
  They can all be followed: the writer names the test and its package, and words the run call without the forbidden terms. Not a defect.
- **Recipes.**
  arras, darn and sampler name the rubric, and each has a Describe row after the perch; tapestry reaches it through arras.
  darn skips Describe only when the review is off too, and sampler skips it only in a run that lands nothing.
  The brief and full forms agree.
- **`describewiring.go`.**
  The move keeps the order of calls, the errors and the values. Its missing coverage is F5.
- **Changed tests.**
  `describe_test.go` and `rubric_test.go` still check what they say. The removed subtest is F5.

## Rejected

- A failed write in `RecordUnrunTests` leaves a stale list, because the pass is already recorded and a resume skips (lens code-correctness, LOW): it needs a local write to fail right after another write to the same directory succeeded, the error is reported, and `NewVerifyGate` has behaved so since before this diff.
- The change description does not name `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` as not run, which the rubric's "Changed tests left unrun" section lists: the guard pass ran it on this tree and it passed (`.lym/verify/verify-2.log:145`), so adding the line would make the description false. The wrong list is F1.
