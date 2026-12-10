---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/shuttleengine/claudeengine/settings.go#settingsDoc
    summary: "Rank 9 still ships includeGitInstructions false without the one-launch check the amended entry requires, and the arbiter's ruling arbiter-r1-303c9b, which orders its revert, is not carried out; the change description, report.md and docs/research/README.md still name rank 9 as made"
    fix: "Carry out ruling arbiter-r1-303c9b (option b of the round-1 finding). (1) In internal/shuttleengine/claudeengine/settings.go, delete the IncludeGitInstructions field and its three comment lines from settingsDoc (lines 272-275), and restore the type's doc comment to its merge-base text: \"its hooks, the run's advisor model and context cap when it sets them, and the session's scope as the last keys.\" (2) In internal/shuttleengine/claudeengine/doc.go, delete the paragraph of lines 413-416 that opens \"Every run's settings document sets `includeGitInstructions` to false.\" with its trailing blank comment line. (3) Regenerate testdata/settings-golden.json so no entry carries the key, with `lym gate test ./internal/shuttleengine/claudeengine -- -run TestBuildSettings_MatchesGolden -update` (the flag settings_test.go defines at updateSettingsGolden); its diff against the merge base should then be empty. settings_test.go no longer asserts the key. (4) In _lym/landing/summary.md, change the opening's \"ranks 2, 4, 6 to 10 and 12\" to \"ranks 2, 4, 6 to 8, 10 and 12\"; delete the \"Rank 9, the git status snapshot.\" bullet under What changes; replace the Design decisions bullet that says rank 9 relies on Claude Code's documentation alone with one that names rank 9 beside rank 3 as left out until one launch checks whether includeGitInstructions false drops the git status block; delete the clause \"and the claude settings test checks `includeGitInstructions` is false\" from the Tests section. (5) In docs/research/tokens/setup-context-2026-12-09/report.md, rewrite the outcome so it reads ranks 2, 4, 6 to 8, 10 and 12 were made, drops \"run sessions set includeGitInstructions to false\", and says ranks 3 and 9 wait on a launch showing that a denied agent type leaves the listing and that includeGitInstructions false drops the git status block. (6) In docs/research/README.md, change the entry's outcome to \"ranks 2, 4, 6 to 8, 10 and 12 were made (`setup-context-cuts`); ranks 3 and 9 wait on a launch check, and ranks 1, 5, 11 and 13 were left out.\""
  - id: F2
    carries: F2
    severity: NIT
    class: decision
    location: docs/research/tokens/setup-context-2026-12-09/report.md:13
    summary: "Rank 11 is left out of a diff whose entry asks for it; the record's ruling arbiter-r1-3e965b accepts the gap, but no added entry records it, so the round's checks keep the finding held"
    fix: "No change to the target. The record's ruling arbiter-r1-3e965b already accepts the gap (rank 11 stays out, follow-up board note setup-context-cu-followup-3e965b), and report.md and docs/research/README.md already say so. The two choices stay the parent's: (a) accept the gap as the ruling does, which closes this finding with no fixer work; or (b) move the nicknames heddle entry off run worktrees outside this diff and update the outcome text to match."
  - id: F3
    carries: F6
    severity: NIT
    class: decision
    location: contracts/stencils/pattern/pattern-directive-judge.md
    summary: "The pointer form of the judge directive reaches every Bouncer judge, not only the Code-Bouncer's; the record's ruling arbiter-r1-19d61c keeps that reach, but no added entry records it, so the round's checks keep the finding held"
    fix: "No change to the target. The record's ruling arbiter-r1-19d61c keeps the wider reach for every Bouncer judge. The two choices stay the parent's: (a) keep the reach as the ruling does, which closes this finding with no fixer work; or (b) give internal/pattern a Code-Bouncer-only judge role with its own pointer stencil and restore pattern-directive-judge.md to its inlined form at the merge base."
prior:
  - id: F1
    status: open
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: The brief rubric now carries `git diff {{.review_base}}..HEAD`, the remerge-diff note and the Rulings rule, its banner names the review_base marker, and TestLoomRubrics checks the range in both code-review rubrics.
  - id: F4
    status: resolved
    answer: wireDarn wraps a failed labels read in entryLabelsError with its own way forward, and preflightTableError keeps that error without the config clause; a TestWire_DarnRecipe row pins it.
  - id: F5
    status: resolved
    answer: "Preflight's stencils check reads every name darnengine.ConditionalPassageStencils returns after CheckMarkers, and a test removes darn-fragment-bug-entry and sees PreflightStencils refuse it. The fixed-differently reason holds: CheckMarkers itself returns a plain read error for a missing main stencil, and a newer copy keeps its own way forward through stencilstore.Read."
  - id: F6
    status: open
  - id: F7
    status: resolved
    answer: The head-equality check is gone; TestAsk_LeavesOutOnlyTheRunParentBlock asserts only literal values, the run-parent line, the parent name, banLine and the no-parent text.
  - id: F8
    status: resolved
    answer: No test in the package asserts includeGitInstructions any longer.
  - id: F9
    status: resolved
    answer: HandBack's doc comment now says output file.
  - id: F10
    status: resolved
    answer: hubLocation's doc comment names the board config.
---

### [BLOCKING] Rank 9 ships unchecked, against the ruling that orders its revert

**Location:** `internal/shuttleengine/claudeengine/settings.go#settingsDoc`

**Issue:** The amended entry says a cut whose mechanism the study marks untested, naming `includeGitInstructions: false` as one, is checked in one launch before lym relies on it.
No launch was made, and the record's ruling arbiter-r1-303c9b orders the field removed from `settingsDoc`, `doc.go` and the settings golden, with rank 9 named beside rank 3 as waiting on a launch.
At HEAD the field is still there (`settings.go:272-275`), with no `omitempty`, so every run session's settings document writes `"includeGitInstructions":false`; `doc.go:413-416` still describes it, and the golden still carries the key in all 16 entries.
The round's fixes only dropped the duplicate assertion from `settings_test.go`.
The prose disagrees with the ruling the same way.
`_lym/landing/summary.md` still lists rank 9 under What changes and justifies it under Design decisions, and its Tests section still claims a settings test checks the key, which F8's fix removed.
The report's outcome and the README index both still count rank 9 among the ranks made and name only rank 3 as waiting.

### [NIT] Rank 11 left out, accepted by a ruling but held

**Location:** `docs/research/tokens/setup-context-2026-12-09/report.md:13`

**Issue:** Carried from round 1's F2.
The record's ruling arbiter-r1-3e965b accepts the gap and leaves no fixer work.
The round's checks resolve a held finding only by an added entry, and the record has none, so the finding is carried at NIT for the parent to close.

### [NIT] The judge's pointer directive reaches every Bouncer judge, kept by a ruling but held

**Location:** `contracts/stencils/pattern/pattern-directive-judge.md`

**Issue:** Carried from round 1's F6.
The record's ruling arbiter-r1-19d61c keeps the wider reach and leaves no fixer work.
The round's checks resolve a held finding only by an added entry, and the record has none, so the finding is carried at NIT for the parent to close.

## Focus departures

- "In internal/shuttleengine/claudeengine/settings.go settingsDoc ... settle whether `includeGitInstructions: false` ships without the one-launch check": followed. It does, and that is F1.
- Prior findings F2 and F6 are held by the parent, and the record's `## Rulings` section settles both, which the rubric says is not raised again.
  The review gate resolves a held finding only by quoting an added entry's title, and the record lists none, so both are carried as NIT `decision` findings whose fix asks for no change.

The other two focus entries were judged and need no finding.
The brief rubric carries the review range and the Rulings rule, and `TestLoomRubrics` checks the range in both code-review rubrics.
A failed labels read keeps its own way forward through `entryLabelsError`.
Preflight reads both conditional fragments by the names `darnengine.ConditionalPassageStencils` returns, never hard-coded in loomcli.
