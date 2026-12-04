---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed name list (Level, Autonomy, autonomy) misses the lowercase `level` the plan's own code uses (goDriver.level, triageLine's level parameter), so a `level == \"full\"` would pass the scan. Card 9 matches an identifier or selector name that is level, Level, autonomy or Autonomy or ends in Level or Autonomy; a grep of production Go under internal and cmd finds no comparison of such a name with a level literal today, so the wider rule raises no false positive. The PATTERN bound also names a package-local constant compared with an operand not named for a level, which the parse-only scan cannot see. scankit parses through parser.ParseFile with no type information, so the unverified type-based alternative does not exist."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Plan round 1 — fixer report

## Changes

- **F1** (cards 4, 8): `cmd/lym#fileLengthRatchet` is under **Edit:** on both cards.
  Card 4's Intent has a File length bullet: `loomcli/wiring.go` (1725), `sheddriver/drive.go` (1393) and, from the self-check, `loomengine/config.go` (1012) do not grow, and each entry drops when its file shrinks.
  Card 8 says the same for `beamcli/dobbydeps.go` (1596).
  From the self-check, card 6 also targets the ratchet and says the same for `landingshed/finalize.go` (1819), which holds `Finalize.configChangeNotice`.
- **F2** (card 8): a tick that finds the owed flag set and no fresh covered note clears it, whatever due line that tick posts.
  On a multi-level tick, the flag clears only once every level's line holding a fresh note has posted.
  `triageLineGoes`' owed clause needs a fresh note to stand.
  The walk gains two rows: a conclusion with no fresh note leaves no line owed, and a failed `halts` post beside a posted `full` line keeps the flag until a later tick posts the `halts` line.
  The harness's fake `Post` can fail one level's post.
- **F3** (card 9), fixed differently, with the reason in the frontmatter.
  The scan now flags three forms: the level constants; a level literal compared with a level conversion or a level-named operand; and `slices.Contains` or `slices.Index` over a composite literal of level constants.
  Contains or Index over `stopclass.Levels()` or `beamsetting.AutonomyValues()` stays allowed.
  A table of parsed snippets pins each matched and allowed form.
  `PATTERN-autonomy-table.md` states the bound review holds.
- **F4** (card 8): the new `plan:internal/dobbyengine#daemon.runTriage` in `triage.go` runs `triageStep` and records the tick.
  `daemon.tick` gains one deferred call to it and loses the intake block's deferred record.
  `Deps.Intake`'s doc is shortened.
  The `daemon` struct comment rewords `intakeReads` and `triageFailures` and adds no field.
  `loop.go` stays at or under 1000.
  `internal/dobbyengine#daemon` is under **Edit:**.
- **F5** (card 6): `internal/hubgeom_test#TestBeamModes_AFailedReadCostsItsOwnValue` is under **Edit:**, with a Tests line saying its root and beam want literals take the triage cadence and types cells.
  Verified: the test compares a whole `boardengine.BeamModes` literal, at `beammodes_integration_test.go:253-275`.
- **F6** (card 4): `slackCLI.hookCmd` and `slackCLI.replyHook` are under **Edit:**, reworded to "while the orch's autonomy is halts or full".
  From the self-check, `TestWireProduction_OrchAutonomousReadsFullAsOn` and `TestPawlDeps_AutonomousReadsFullAsOn` move from **Uses:** to **Edit:** so their docs drop "is on".
- **F7** (card 5): the Intent rewords `severe.go`'s file header.
  From the self-check, it also rewords `doc.go`'s Slack-reach paragraph, which has "level is on" and "autonomy on".
- **F8** (card 8): the deletion line now places each subtest:
  - `PrimeDip` is dropped.
  - `OutageBelowFull` and `OutageAtFull` become the gap rows across a restart.
  - `UnreadLevelHoldsNothing` becomes the chain-fails case.
- **F9** (card 1): dropped the unknown-level fallbacks from `WithLaunchFacts` and from the toggle.

`lym loom validate-plan` returns `ok: true`.
Its informational `caller-uncovered/5` note names `.On` at `battenshed/stophold.go:32,58` and `slackengine/forwarding.go:48,117`.
Those are `On` fields of other types (`reading.On`, `forwarding.On`), not `AutonomyLevel.On`, so no card needs them.

## Self-check

- fix-affected-set, BLOCKING: the ratchet set also holds `loomengine/config.go` (card 4) and `landingshed/finalize.go` (card 6). Fixed: card 4's bullet names `config.go`, and card 6 targets the ratchet with its own line.
- fix-affected-set, LOW: `dobbyengine/doc.go:336` still says "autonomy on". Fixed in card 5's doc.go line.
- fix-proposal, MEDIUM: the scan's name list misses a lowercase `level`. Fixed: the name rule widened, and F3 is marked fixed-differently.
- fix-proposal, out of lens: the two seam tests' docs say "is on". Fixed: both moved to card 4's **Edit:** with reworded docs.
- fix-claims, LOW: "keeps today's rule" was wrong for a failed due-only post. Fixed: the sentence now states the rule without claiming it is today's.
- fix-consistency, LOW: the twin `intakeReads` comment was left stale. Fixed: card 8 rewords it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
