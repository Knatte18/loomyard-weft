---
round: 1
focus:
  - 'internal/shuttleengine/claudeengine/resume.go: the diff changes processLiveness only, while liveHolder, SessionHolder, CheckResume, checkResumable and registryHoldsLiveEntry (and through it resumeConfigDir) still look up entry.PID in the reader''s namespace. Settle what each does for a live session registered in another PID namespace, including whether a resume or relaunch (relaunch.go, stepstop.go, orchcli/start.go) can then start a second process on one session.'
  - 'internal/shuttleengine/claudeengine/prober.go: a confined session read from outside now never reads dead. Settle what this leaves for one whose process really is gone without a process-ending SessionEnd, tracing the dead-process check in wait.go, settle in sessionstate.go, and the tender revive and loom resume paths, against the Expected line of the decision record''s goal.'
  - 'Root cause: the decision record reports a live claude process read as dead, mail left unread and revive skipping it. Settle whether the PID namespace explanation is borne out by how a confined session is launched and where its registry is written, and whether reading it unproven is enough for each reported symptom, mail delivery included.'
  - 'writtenInOtherPIDNamespace and the pidDomain field: settle whether the assumed format and the suffix comparison match what Claude Code really writes, and how the fallbacks behave (empty pidDomain, unreadable own namespace, a different machine id, a reader that is itself confined reading entries written outside).'
  - 'internal/shuttleengine/claudeengine/prober_linux_test.go and the doc comments in doc.go, resume.go and internal/proc: settle whether the test cases would fail without the fix and cover the mixed case of an own-namespace entry beside a foreign one, and whether the prose matches the code and the comment conventions.'
---
The seed reading covered the single commit in the range and the other registry readers it sits beside.
The decision record holds only the goal, with no interview, so the goal's symptom and Expected lines are the answer key for scope.
