---
round: 1
entries:
  - key: second-resume-stop-same-halt-not-restepped
    status: closed
    finding: F1
    reason: "8f1a2f1f7: resumeRestep starts a fresh watch when w.baseline differs from the persisted written time, HaltQuiet compares it with childModified from judgeRun, and OncePerStopAndAcrossARestart wants 2 spawns; the omitted p.resume clearing is not needed since a new stop write moves that time."
  - key: live-driver-strand-blocks-restep
    status: closed
    finding: F2
    reason: "8f1a2f1f7 and e254d1ad8: resumeRestep waits only on driverLocksHeld and doubles its interval to binaryRestepCeiling; not-parked and busy refusals are left uncounted so a driver that parks later is still resumed by lym loom start, whose Resume stencil section launches the loop at once; tests and summary updated."
---
