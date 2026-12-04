---
round: 2
focus:
  - "Cards 4 and 8 against PATTERN-file-length: `cmd/lym/filelength_test.go` pins `internal/loomcli/wiring.go`, `internal/sheddriver/drive.go` and `internal/beamcli/dobbydeps.go` at exact line counts. Do the cards that edit these files target the ratchet and say what each file's line count and entry do, and does any other card edit a ratcheted file?"
  - "Card 8 and `internal/dobbyengine/loop.go`, which sits close to the 1000-line cap and off the ratchet: does the card's added `Deps.Triage` field and triage step in `daemon.tick` fit, and does the card say where the code goes?"
  - "Card 8's owed-line rule against `postTriage` in `internal/dobbyengine/triage.go` and against decision D8: when is `LineOwed` set and cleared, including a tick with no fresh covered note and a tick where one level's line posts and another's fails? Do the tests the card names walk those cases?"
  - "Card 9's scan against the declared PATTERN-autonomy-table entry (Go branches ask `stopclass`'s settlement table): which forms of a level branch does the planned scan flag, which does it leave to review, and is that bound stated? Check today's sites such as the `AutonomyFullText` comparisons in `internal/boardengine/beammodes.go`, and whether `scankit` can match on operand type."
  - "Card 8's deleted and narrowed tests, each read whole against the card's account: `TestIntakeStep_UnderFull`, `TestIntakeStep_BelowFullConcludesOnly`, `TestIntakeStep_HoldsWhatFullCannotVouchFor` (its subtests in `internal/dobbyengine/intake_test.go`), `TestRecordEvents_DobbyActs` and `TestHubIntakeDeps_ReadsTheBoard`. Does every check land somewhere or carry a reason for being dropped?"
  - "Card 6's claims in the code: who consumes `TaskKeys`, which JSON number types reach `checkTaskSetting` through `entryTaskSetting`, whether `ConfigSpec` leaves the local layer open to the new triage cadence and types keys, and how the hub default file's denial path treats them. Do the card's hubgeom view tests, `TestBeamModes_AFailedReadCostsItsOwnValue` in `internal/hubgeom/beammodes_integration_test.go` included, cover the two new `boardengine.BeamMode` cells?"
  - "Card 7 in the code: does `RenderRoleFile` fill the markers the card relies on, and does `TestStencils_TopLevelMarkers` accept the new stencil file as the card describes?"
  - "Card 2's migration test: the walk mails moved-keys and run_settings notices as well as reinterpretation and carry notices. Does the card's `orchMail` assertion hold against every notice one walk and a second walk mail?"
  - "Cards 4 and 5, user-visible and file-header text naming the retired `on` level: search `internal/slackcli/hook.go` (`slackCLI.hookCmd` help, `replyHook` doc), the file header of `internal/dobbyengine/severe.go` and the rest of the repository for text the plan's cards leave saying autonomy is on."
  - "Card 1: for each fallback it prescribes for a level outside `off`, `halts` and `full` (in `WithLaunchFacts` and the toggle), is there a named input that reaches it past `hubgeom.Autonomy` and `LookupAutonomy`?"
  - "Card 9's stated tier0 cost for the new scan, and the plan's summed tier0 estimates against the 60-second plan budget: is each plausible against comparable existing scans?"
---

The entries cover the areas the plan's fixes will touch and the claims not yet traced in the code.
