---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/04-run-sites-ask-table.md
    summary: "Cards 4 and 8 edit files the file-length ratchet pins at exact counts (internal/loomcli/wiring.go 1725, internal/sheddriver/drive.go 1393, internal/beamcli/dobbydeps.go 1596), and no card targets the ratchet in cmd/lym/filelength_test.go, so any change in those line counts breaks PATTERN-file-length's test."
    fix: "Add `cmd/lym#fileLengthRatchet` under **Edit:** on card 4 and on card 8 (a combined validate-plan --overlay run admits both). In card 4's Intent, say that loomcli/wiring.go and sheddriver/drive.go must not grow and that their fileLengthRatchet entries drop to each file's new count when it shrinks. In card 8's Intent, say the same for beamcli/dobbydeps.go. Unverified: the net line change each card's edits make to those three files."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/08-beam-triage.md
    summary: "Card 8 sets LineOwed on every intake conclusion at every level and keeps it until a line posts, so a conclusion that leaves no fresh covered note leaves the flag standing. A later fresh batch note then sends a line on the next tick, skipping its triage_batch_min. Today's postTriage drops an owed line that has no unseen note (internal/dobbyengine/triage.go, postTriage), and D8 owes a line only while a fresh note stands."
    fix: "In card 8's Intent under Memory and when a line goes, keep today's rule: a tick that finds the owed flag set and no fresh covered note clears it. The flag outlives a tick only while a fresh covered note stands and its line failed to post. Also say what one level's failed post does to the flag when another level's line posted on the same tick: the flag clears only once every level's line holding a fresh note has posted. Add both cases to TestTriageStep_ListsCoveredNotesByCadenceAndLevel's walk."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/09-autonomy-table-pattern.md
    summary: "Card 9's scan flags only ==, != and switch cases that name one of the nine level constants. A level branch in any other form passes: a literal or a package-local constant (today's boardengine root.Value == AutonomyFullText, internal/boardengine/beammodes.go:190,358, or string(level) == \"full\"), a comparison of two level values, or slices.Contains over a hand-picked level list. So the scan does not hold PATTERN-autonomy-table's \"Go branches ask it\" for the forms the focus names."
    fix: "Widen card 9's match rule. Flag a comparison or switch case one of whose operands is a string literal naming a level (off, halts, full, true, false, unattended) while the other is a conversion to stopclass.Level or dobbyengine.AutonomyLevel, or a selector or identifier named Level, Autonomy or autonomy. Flag a slices.Contains or slices.Index whose list is a composite literal holding a level constant. Keep slices.Contains or Index over stopclass.Levels() and beamsetting.AutonomyValues() allowed. State in pattern/PATTERN-autonomy-table.md the bound the parse-only scan cannot see, a comparison of two level-typed variables, as held by review. Unverified: whether scankit offers type information, which would let the scan match on operand type instead."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/08-beam-triage.md
    summary: "internal/dobbyengine/loop.go is at 992 of PATTERN-file-length's 1000-line cap and is not on the ratchet. Card 8 adds Deps.Triage with its doc and a triage-step block in daemon.tick beside the intake block (loop.go:238-240, 886-894), and plans no room for that growth."
    fix: "In card 8's Intent, say that loop.go stays at or under 1000 lines. Keep daemon.tick's addition to one call of a triage helper in internal/dobbyengine/triage.go, which runs triageStep and records the tick. Shorten the Deps.Intake doc as Deps.Triage joins it, since IntakeDeps loses Notes."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:affected-set
    location: _lym/plan/06-triage-cadence-keys.md
    summary: "Card 6 adds TriageCadence and TriageTypes to boardengine.BeamMode and reads them in readBeamSettings, but lists only TestBeamModes among hubgeom's view tests. TestBeamModes_AFailedReadCostsItsOwnValue (internal/hubgeom/beammodes_integration_test.go:222) builds a whole boardengine.BeamModes want literal for the root and the beam, without the two new cells."
    fix: "Add `internal/hubgeom_test#TestBeamModes_AFailedReadCostsItsOwnValue` under **Edit:** on card 6 (a combined validate-plan --overlay run admits it), and say in its Tests list that its want literal takes the root's and the beam's triage cadence and types cells. Unverified: the comparison that test runs on the literal, read only as far as the literal at lines 253-275."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-run-sites-ask-table.md
    summary: "The Slack hook's command help (internal/slackcli/hook.go:81, in slackCLI.hookCmd) and replyHook's doc (hook.go:163) say \"while the orch's autonomy is on\", and no card targets them, so after card 4 the help names a level D1 retires."
    fix: "Add `internal/slackcli#slackCLI.hookCmd` and `internal/slackcli#slackCLI.replyHook` under **Edit:** on card 4 (a combined validate-plan --overlay run admits both), with an Intent line rewording both texts to \"while the orch's autonomy is halts or full\"."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/05-dobby-sites-ask-table.md
    summary: "Card 5 edits severe.go's members but not its file header, whose line 10 says \"when autonomy is on\", a level name D1 retires."
    fix: "In card 5's Intent, add that severe.go's file header is reworded to name halts or full where it says autonomy is on, as card 2 names reinterpret.go's file header in its Intent. Add no file self glyph, since redundant-file-target refuses a file beside its members on one card."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/08-beam-triage.md
    summary: "Card 8 says TestIntakeStep_HoldsWhatFullCannotVouchFor's cases are the gap hold, the first-triage hold, the held note never coming due and a restart's hold. Its subtests are PrimeDip, OutageBelowFull, OutageAtFull and UnreadLevelHoldsNothing (internal/dobbyengine/intake_test.go). The card's list names two cases the test lacks and leaves UnreadLevelHoldsNothing out."
    fix: "Rewrite card 8's deletion line to name each subtest and where it goes. PrimeDip is dropped with the full-since and full-left times. OutageBelowFull and OutageAtFull become the walk's gap-past-the-bound rows across a restart. UnreadLevelHoldsNothing becomes the walk's case of a covered note whose chain fails at one tick and is not held after."
  - id: F9
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/01-autonomy-level-names.md
    summary: "Card 1 prescribes a fallback for a state no caller produces: WithLaunchFacts reads the off line for a level its map lacks. Paths.Autonomy is hubgeom.Autonomy passed straight through, which answers only a level LookupAutonomy checked or off (internal/orchcli/paths.go:35), and a nil seam already reads off."
    fix: "In card 1's Intent, drop \"a level the map lacks reads the off line\" from the WithLaunchFacts bullet, and drop \"a level outside them stepping to off\" from the toggle bullet, since stepping by index over stopclass.Levels needs no case for an unknown level."
---

### [BLOCKING] No card keeps the file-length ratchet in step with the files it edits

**Location:** `_lym/plan/04-run-sites-ask-table.md`, and card 8

**Issue:** `cmd/lym/filelength_test.go` lists `internal/loomcli/wiring.go` at 1725 lines, `internal/sheddriver/drive.go` at 1393 and `internal/beamcli/dobbydeps.go` at 1596, and `wc -l` gives exactly those counts today.
Card 4 edits `loomCLI.wire`, `goDriverDepsFor` and `autonomySettingLookup` in `wiring.go`, and `Deps` and `goDriver.facts` in `drive.go`.
Card 8 edits `hubDobbyDepsStarting` in `dobbydeps.go`.
PATTERN-file-length fails a listed file that grows, and fails a listed file that shrinks until its entry is lowered.
No card targets the ratchet, so a net change of a single line in any of the three files breaks that test.
A broken listed constraint is BLOCKING.

### [MEDIUM] An intake conclusion's owed line never clears without a fresh note

**Location:** `_lym/plan/08-beam-triage.md`

**Issue:** The card sets `LineOwed` on every intake conclusion, at every level, and says "the owed flag stays until a line posts".
Today's `postTriage` clears an owed line when no unseen note stands.
Under the card's rule, a conclusion with nothing fresh leaves the flag set.
The first fresh `batch` note filed later then satisfies "an intake conclusion owes a line" at once, bypassing its `triage_batch_min`.
D8 owes the line only while a fresh note stands.
The card does not say how a tick with two levels' lines treats the flag when one post fails and the other succeeds.

### [MEDIUM] Card 9's scan leaves common level-branch forms unflagged

**Location:** `_lym/plan/09-autonomy-table-pattern.md`

**Issue:** The scan matches only the nine named constants as `==`, `!=` or `switch` operands.
It misses literal level text, package-local constants such as today's `AutonomyFullText`, comparisons of two level values, and `slices.Contains` over a hand-picked level list, all of which decide by level without asking the table.
The PATTERN entry the card declares is marked `(test)`, so its test has to catch the forms a branch takes.

### [MEDIUM] Card 8 has no room in loop.go under the 1000-line cap

**Location:** `_lym/plan/08-beam-triage.md`

**Issue:** `loop.go` holds 992 lines and is not on the ratchet.
The new `Triage` field and its doc, plus a second step block in `daemon.tick`, can push the file past 1000.
The card does not say where that code goes.

### [MEDIUM] Card 6 misses a hubgeom test that builds a whole BeamMode literal

**Location:** `_lym/plan/06-triage-cadence-keys.md`

**Issue:** `TestBeamModes_AFailedReadCostsItsOwnValue` builds a full `boardengine.BeamModes` want value for the root and a beam.
Card 6 adds two fields that `readBeamSettings` fills from the template, so that literal no longer describes what `BeamModes` returns.
Card 1 lists the test, for its `"on"` cell, but card 6, which adds the cells, does not.

### [LOW] The Slack hook's help still says autonomy is on

**Location:** `_lym/plan/04-run-sites-ask-table.md`

**Issue:** `internal/slackcli/hook.go:81` is the `hook` command's help text and line 163 is `replyHook`'s doc; both name the retired "on" level.
Card 4 targets only `wireProduction` and `slackcli/doc.go` in that package.

### [LOW] severe.go's file header keeps "autonomy is on"

**Location:** `_lym/plan/05-dobby-sites-ask-table.md`

**Issue:** Line 10 of `internal/dobbyengine/severe.go` sits in the file header, which no member glyph covers.
Card 5 edits the file's members, so it cannot add the file glyph.
Its Intent has to name the header, as card 2 does for `reinterpret.go`.

### [LOW] Card 8 misdescribes the cases of the test it deletes

**Location:** `_lym/plan/08-beam-triage.md`

**Issue:** The test's four subtests are `PrimeDip`, `OutageBelowFull`, `OutageAtFull` and `UnreadLevelHoldsNothing`.
The card names a first-triage hold and a held note never coming due, neither of which the test holds, and does not name `UnreadLevelHoldsNothing`.
Each behaviour does land in the broad test's walk, so the defect is the card's account, not a lost case.

### [LOW] Card 1 prescribes fallbacks for levels no caller produces

**Location:** `_lym/plan/01-autonomy-level-names.md`

**Issue:** Both the launch line and the toggle take their level from `hubgeom.Autonomy`, which after card 1 answers only `off`, `halts` or `full`.
The prescribed "unknown level" branches handle a state the code's own guarantees rule out.

## Rejected

- The affected-set lens's flag on `internal/dobbyengine/severe.go:734`: that line is `warnSlackReach`'s doc, and card 5 already edits `daemon.warnSlackReach` and rewrites its line. The file-header half stands as F7.
- The guard-reach lens's toggle half of its fallback finding, as a separate defect: stepping by index over `stopclass.Levels` sends an unknown level (index -1) to `off` with no branch of its own, so it is folded into F9's wording fix and is not a finding by itself.

## Focus departures

- "Card 6: are the claims about `TaskKeys` consumers, the JSON number types that reach `checkTaskSetting`, local-layer openness, the hub default file's denial and the settings view true in the code?" Driven only for the settings view (F5). The `entryTaskSetting` number type, `ConfigSpec`'s local-layer openness and the hub default denial path were not traced within this round's budget.
- "Cards 7 and 8 against each other ...: Do the import, marker-fill and scan-test claims of card 7 hold in the code?" Driven only for the imports: neither `loomengine` nor `driftengine` imports `orchengine`, and `OnDemand` range loops pick up a new file. `RenderRoleFile`'s marker fill and `TestStencils_TopLevelMarkers` were not read.
- "D2 migration ...: Are the mail-once and second-walk claims true?" `rewriteHubFile` and `renameProfileValues` match a boolean node's text, as card 2 says, and Go reads no other stamped level: `HaltFacts` records none, and stamped notices are not parsed. The walk also mails a moved-keys notice and a run_settings notice beside the reinterpretation and carry notices, and whether card 2's `orchMail` assertion counts those was not settled.
- "Card 8's deleted and narrowed tests: read ... whole". Only `TestIntakeStep_HoldsWhatFullCannotVouchFor` was read whole (F8). `TestIntakeStep_UnderFull`, `TestIntakeStep_BelowFullConcludesOnly`, `TestRecordEvents_DobbyActs` and `TestHubIntakeDeps_ReadsTheBoard` were not compared check by check.
- "PATTERN fit and card 9: ... is its stated tier0 cost plausible?" The scan's 3-second estimate was not measured.
