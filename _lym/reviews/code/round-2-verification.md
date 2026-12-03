---
round: 2
entries:
  - key: session-resume-without-run-dir-under-auto
    status: closed
    finding: F1
    reason: "3cf86ff9b adds launchRequest.resume, set in Claude.Prepare, and resolveLaunchAccount zeroes launch.session for a resume no run record decides, so unboundAccount and settleRow pick with activeLaunch{} as launchConfigDir and resumeConfigDir do; a new test in resume_test.go pins carry, check and launch on one account"
---
