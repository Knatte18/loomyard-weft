---
round: 2
focus:
  - "Stored state after the removal of the deploy row from the settlement table: a hub or beam may hold a beam.autonomy_cells override such as deploy@full. In internal/dobbyengine/autonomycells.go (the load's read loop and CheckAutonomyCells) and internal/stopclass/cells.go, does such a leftover still block a beam config write or show as a refused override, and does any test pin the answer? Does a genuinely unknown cell name still get refused?"
  - "Code that served only the removed area: check shuttleengines.HostInstalls and the HostInstall type and functions in the shuttleengine, claudeengine and codexengine packages, standalonestate.UserStateHome, runproc.EndListed and DecodeRecord, configengine.Dirs.OpenLayer with envsource.BuildThrough, lymcwd.NamedWorktreeThrough, and creelfake Hubs.Startable and SetUnstartable. Does any remain without a production user, and where one was removed, do any callers, tests, doc.go lines, envkit nil-legal entries or pattern/PATTERN-child-processes.md lines still name it or lose coverage of behaviour that is still shipped?"
  - "internal/creelengine/doc.go, the Peers section: does what it says about a peer whose process cannot be read, including on a kernel with no pidfd, match what resolve in internal/creelengine/server.go refuses?"
  - "internal/orchcli/doc.go, the relaunch prompt's doc: does it agree with contracts/stencils/orch/orch-template-exit-relaunch.md on both the beam's stop button and the stop button on the prime's status bar?"
  - "_lym/landing/summary.md, the Merge danger section: does the stated blast radius cover what the diff can break, including the creel daemon, the Slack relay's start, reed's session boot, proc's memory caps, hubregistry and configreg?"
---
