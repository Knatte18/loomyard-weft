---
round: 3
focus:
  - "Resume under auto with no usable run directory (empty spec.ResumeRunDir, or a record that is absent, on default or on an unregistered number): do CarryTranscript and CheckResume (resumeConfigDir and launchConfigDir in internal/shuttleengine/claudeengine) and Claude.Prepare's resolveLaunchAccount and settleRow pick with the same session inputs and land on one account, with and without a told worktree? Include the orch resume in internal/orchcli/start.go resumeOrch, and check what test holds this."
  - "Resume under auto with a usable run directory: after any change to how a resume picks, do the carry, the check and Prepare still read one account.json, and do fresh launches still rate accounts by the launch's own kind and model?"
  - "internal/dobbyengine/starts.go startReady: on each early return (catch-up owed, beam.max_runs 0, holdReadyBeam), what happens to an AccountWait recorded on an earlier tick, and do BuildView, the dobby wait line and startReady's doc comment agree with it?"
  - "D10 of _lym/discussion/decision-record.md against internal/battencli/accountpick.go AdmitTaskStart (reserves with an empty kind and model) and internal/shuttleengine/claudeengine/sessionledger.go recordLaunch (removes a reservation only at a status line call that carries activity): does an Added after Discussion entry amend D10 for either, and does the code match the amended text?"
---
