---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/stopclass/actions.go#Actions
    origin: handler
    summary: "stopclass.Actions is exported from a production file but only tests call it, which PATTERN-test-only-code forbids"
    fix: "In internal/stopclass/actions.go delete func Actions. RenderActions already ranges over actionOrder, so nothing in production needs it. In internal/stopclass/export_test.go (package stopclass, which already imports maps and slices) add func Actions() []Action { return slices.Clone(actionOrder) } with a one-line doc comment. Reword RenderActions's doc comment, which says 'in the order Actions returns them', to say 'in the order of the table's rows', and drop any other doc line that names Actions as production API (the doc.go paragraph names Decide and RenderActions only, so it needs no change). TestDecide_ActionRows in package stopclass_test keeps calling stopclass.Actions() through the export. A grep of internal and cmd found no other caller outside actions.go and stopclass_test.go. Unverified: that the export_test.go declaration compiles beside TableActions, which is not built here."
  - id: F2
    severity: MEDIUM
    class: design
    location: internal/dobbyengine/triage.go#advanceTriage
    origin: lens:code-correctness
    summary: "a state record written before the change keeps its seen and due_listed sets, so the first tick skips those notes instead of holding them, and they come due again later"
    fix: "In advanceTriage, when first is true (memory.Since is zero) set memory.Seen and memory.DueListed to nil before the loop over reading.Notes, so every covered note on the board is held at the first triage as D7 and D8 ask, those the prime's dobby listed before included. Decide in the same edit whether memory.LineOwed is also cleared on first; D8 says the record counts as no triage yet, and an owed flag from the old build has no fresh note to list after the hold. In internal/dobbyengine/intake_test.go, change oldTriageRecord so its seen set names a note that stays on the board (for example before-upgrade) and make the ARecordOfAnOlderBuildCountsAsNoTriageYet row assert that note is in Held and in no later line; today the seeded slug 'gone' is off the board, so the test cannot catch this. Unverified: that no other writer of State.Triage.Seen relies on it surviving the first tick."
  - id: F3
    severity: MEDIUM
    class: consistency
    location: internal/hubreconcile/ensure_integration_test.go#TestEnsure_StaleWalk
    origin: handler
    summary: "the board's whole-tree clean assertion became a config-dir-only check with no Loosened-Check trailer on the commit that did it"
    fix: "In TestEnsure_StaleWalk restore the strength of the old check. Keep assertClean for primeRecords and pairRecords, and for the board assert that git status --porcelain lists nothing but board.json, for example by adding assertBoardCleanBut(t, board, \"board.json\") that runs gitkit.GitStatusPorcelain over the board with the pathspec ':(exclude)board.json', in place of assertConfigDirClean. If the board is dirty for another reason than the run_settings rewrite, make the walk commit it instead and keep assertClean(t, board) as it was. The commit that made the change, 9e60933e8, carries no Loosened-Check trailer; a commit-message change is outside the fixer's write surface, so the fix lands in the test and the trailer gap is left for the run's parent to accept. Unverified: why the board checkout is dirty after the walk; RewriteEntrySettings was read only to its signature and doc comment, which say it saves, renders and syncs."
  - id: F4
    severity: NIT
    class: consistency
    location: internal/reedengine/bar.go:216
    origin: lens:code-affected-set
    summary: "autonomyOnCondition keeps the retired level name though it now matches AutonomyToggleHalts"
    fix: "Rename autonomyOnCondition to autonomyHaltsCondition in internal/reedengine/bar.go at its declaration, its use in autonomyToggleShownCondition and its use in autonomyButtonFormat, and update the comment above it. The fork found bar.go the only user; a grep of internal/reedengine for the old name confirms before the edit."
---

### [BLOCKING] stopclass.Actions is a test-only function in a production file

**Location:** `internal/stopclass/actions.go#Actions`

**Issue:** `PATTERN-test-only-code` says a function only tests call lives in a `_test.go` file or a test-support package, never a production file.
`Actions()` has no caller outside `internal/stopclass/stopclass_test.go`; `RenderActions` ranges over `actionOrder` itself.
The exported accessor therefore breaks a listed `(test)` constraint, and it also widens the package's public surface for no production reader.

### [MEDIUM] A pre-change state record is not treated as "no triage yet" for its seen sets

**Location:** `internal/dobbyengine/triage.go#advanceTriage`

**Issue:** D8 says a record written before the change counts as no triage yet, and D7 says the first triage holds every covered note, those the prime's dobby listed before included.
The first-triage test is `Since.IsZero()`, which the renamed key satisfies, but the loop skips any note already in `Seen` before it reaches the `first` branch.
A covered note the old build listed stays out of the held set, so it is listed again as due at `triage_wait_h`.
The old-record test seeds only a slug that is off the board, so it cannot see this.

### [MEDIUM] The board's clean assertion was narrowed without a Loosened-Check trailer

**Location:** `internal/hubreconcile/ensure_integration_test.go#TestEnsure_StaleWalk`

**Issue:** At the review base the test asserted the board checkout clean with `assertClean`.
The diff replaces that with `assertConfigDirClean`, which looks only at the config directory.
The rubric counts a widened or removed assertion in a test that exists at the base as a finding unless a `Loosened-Check:` trailer names it with a measured cause, and commit 9e60933e8 has none.
The new fixture rewrites an entry's `run_settings` in `board.json`, which is plausibly why the board is dirty, but the test now says nothing about every other board path.

### [NIT] A level constant keeps the retired name

**Location:** `internal/reedengine/bar.go:216`

**Issue:** `autonomyOnCondition` still names the retired level `on`, though the diff changed the word it matches to `autonomy-halts` and its neighbours to `Halts`.

## Rejected

- code-tests F1, the Bouncer's fail-closed bound untested: `internal/loomcli/wiring_test.go:257` asserts `c.env.FullAutonomy()` is true over a level that does not read.
- code-tests, no test for a second walk changing nothing: `TestEnsure_StaleWalk` runs a second `Ensure` and asserts no commit, byte-identical files and no mail (`ensure_integration_test.go`, the block after the first walk's assertions).
- code-correctness F2, a note whose chain is unread at the first tick is later listed as new: D8 says such a note is neither listed nor held and gains no set, and the first-triage hold names covered notes only, so the code follows the text.
- code-correctness F3, `due` built from fresh unseen notes: D8's due rule names a listed note, but D9 has the orch take any covered note still a note past `triage_wait_h`, so a due line at that age agrees with it; the wording is ambiguous, and the case needs a `triage_batch_min` above `triage_wait_h`.
- code-scope, `landingshed` `unnamedBeamKeys` gaining the four triage keys: plan card 06 asks for it in its own text (`_lym/plan/06-triage-cadence-keys.md` line 67).
- code-affected-set, `beamsetting` importing `stopclass` against PATTERN-leaf-packages: that background has no `beamsetting` entry, and the `landingshed`, `hubreconcile` and `orchengine` import lists already name `beamsetting`.
- code-tests, `wantClosedText` asserted on two rows only, and the 14-row `Detector` table of the level scan: the first is a small assertion on existing rows and the second is the guard's own proof; neither duplicates a covering test.
- The `internal/testkit/tmuxrec/testdata/session-*.json` edits: they record the status bar's format string, which D1's `autonomy-halts` word changes, so the answer key licenses them. The `PATTERN-config-layers` and `PATTERN-leaf-packages` edits are the two the decision record's constraints section asks for.
- The `Loosened-Check` trailer on the removal of `TestOrchAutonomy_KeepsEachLevel`: the level mapping that test called is deleted, so no behaviour is left to assert.
