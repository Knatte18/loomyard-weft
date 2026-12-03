---
round: 1
entries:
  - key: session-resume-without-run-dir-under-auto
    status: open
    finding: F1
    reason: "cb6c90be5 and 4fe8e026a set ResumeRunDir at both sites, but Runner.start calls sweepOrphansOpportunistic (run.go:671) between checkResume and engine.Prepare, and sweepOrphans removes the previous session's run directory once its strand is gone and it is older than twice StartupTimeoutS (a StopStrand-stopped session is not kept), so resolveLaunchAccount finds no account.json and picks anew, possibly off the account CarryTranscript and CheckResume read"
  - key: pacing-keys-named-short-in-overview
    status: closed
    finding: F2
    reason: "847afb71e names all six pacing keys in full as claude.pacing.<key> in the account passage at docs/overview.md:530-531"
---
