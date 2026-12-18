---
round: 2
focus:
  - "pattern/PATTERN-child-processes.md `## Run process owner` and its Enforcement bullets: do all lists of functions allowed to end or signal a run's processes include runproc.SuspendRole, which internal/orchcli/cli.go's endDobby now calls, consistent with internal/runproc/doc.go?"
  - "internal/sheddriver/driverules.go decideDrive and repairCount: does a resume stop (stop.ResumeStop) re-step without consuming the driveRepairCap budget of interrupted stops at the same stop key, so a repeated beam stop during one row does not hand the run back halted? Check doc.go and TestDecideDrive match."
  - "internal/orchcli (endDobby wired in wireCLI, cli.go) and its tests: does some test fail if the dobby end goes back to runproc.EndRole, by checking the end notice read for a process below the dobby carries Resumes true?"
  - "contracts/specs/loom-status-spec.md: does it have a section for the loop envelope's resume_stop key, and does its deliberate_stop section no longer claim that any lym end sets that key?"
  - "internal/orchcli/stop.go, cli.go endDobby comment, internal/orchcli/doc.go lines near 126-127 and _lym/landing/summary.md: do the claims about which BeamDown callers (beam stop, batten cancel StopBeam, pawl Beam-Down step) end through SuspendRole, and which function each end uses, match the code?"
---
