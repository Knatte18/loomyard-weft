---
round: 1
entries:
  - key: tenting-restart-stops-before-tenter-check
    status: closed
    finding: F1
    reason: "e408c9b20 (with 0d24092da) moves resolve-and-check into Runner.checkTenterStart (tenter.go), Run.restartOnTentingChange calls tenterAcceptsRestart before relaunchUnderAccount so a refusal leaves the session running, logs once per episode via tentingWatch.refusals and notices once via runner.notifier with the ApproveLine, Runner.TentingChanged returns the refusal so orchengine/restart.go logs via w.tenting.failures and never calls Resume, and the refusing-tenter row in TestWait_UsageLimitSwitchRelaunchesInTheRun asserts no EndStrandProcess or RelaunchStrand"
  - key: tenting-restart-no-resume-capability-guard
    status: closed
    finding: F2
    reason: "e408c9b20 adds Run.resumable in tentingrestart.go, checked before the idle probe, which returns false when SessionID is empty or run.engine is no SessionResumer, logged once per run (at Warn rather than Debug, a non-blocking choice), and doc.go notes it beside the opened-session sentence"
  - key: bolt-git-common-dir-no-placeholder
    status: closed
    finding: F3
    reason: "e408c9b20 adds tenting.PlaceholderBoltGitCommonDir = bolt_git_common_dir, filled in ForAgent (non-empty boltDir only) from dotgit.Read(boltDir).CommonDir and failing like the git_common_dir branch, with TestForAgent/SetsTheBoltsGitCommonDir over a .git file into a separate common dir; doc.go names it, overview.md and template.yaml now list the git common dirs of both, and summary.md names ${bolt_git_common_dir}/hooks and /config"
---
