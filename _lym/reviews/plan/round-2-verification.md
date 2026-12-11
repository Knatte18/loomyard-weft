---
round: 2
entries:
  - key: card7-facts-reads-reed-json-for-driver
    status: closed
    finding: F21
    reason: "Card 6 drops DriverGUID and gives Record a Driver bool (06:50), Decide admits and refuses loom-resume on it (06:71, 06:97), card 7 step 2 sets Driver from loomengine.IsDriverStrand over ScanStrandIdentities records and reads no reed.json (07:50), and the overview says the driver is found by its record's name (00:42)."
  - key: card8-driver-resume-skip-restart-refusals
    status: closed
    finding: F22
    reason: "Card 8 has loom-driver and loom-resume call c.refuseRestart with the context, a buffer and retryStart or retryResume before any start or wake, record a refusal as the failed result, and loom-resume takes LoomBootstrapLock, passes it to refuseOverUnfinishedMerge and releases it on every path, matching resume.go:340-353 and the refuseRestart signature in ownercheck.go."
---
