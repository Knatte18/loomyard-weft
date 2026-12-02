Fixed: every comment the report lists as wrapped or over-long now reads one sentence per line.
The fix is one commit, `fix: break the intake and triage comments one sentence per line`.
It touches comments only, in `internal/beamcli/dobbyintake.go`, `internal/boardengine/beammodes.go`, `internal/boardengine/doc.go`,
`internal/dobbyengine/intake.go`, `internal/dobbyengine/intake_test.go` and `internal/dobbyengine/triage.go`.

Left: the tier1 failures in `internal/battencli`, which now run because the comment check passes.
They are `TestBattenIntegration_*`, `TestWorktreeCreate_ForksFromTheBeam` and `TestBeamLanding_ReachesWorktreeCreateSkip`.
Each fails in `CreateWorktree` with "worktree runs on auto, but no account the hub's letters map to holds a login on this machine".
That comes from this machine's Claude account logins and the hub's account letters, not from the comments or from the intake and triage code.
Clearing it means changing the machine's account setup or the tests' account fixture, which is a choice the record and plan do not make.
Tier0 passes.
