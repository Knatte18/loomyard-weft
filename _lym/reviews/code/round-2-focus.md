---
round: 2
focus:
  - "internal/gatecli/farmssh.go runFarmStart and startFarmInBackground: from a narrowed session with a live farm listener, does a gate call still write the start stamp and spawn a child that refuses, suppressing farm starts for farmStartRetry?"
  - "internal/tendercli/deps.go HubDeps: from a narrowed session, does the lift's PushOwed read another pair's git state outside the narrowed domain, so that pair lands under SpawnFailed instead of being skipped silently?"
  - "internal/runpusher/start.go start against docs/overview.md, runpusher's doc.go and pattern/PATTERN-pair-remote.md: do the docs' statement of which pushers a narrowed session starts match what boardengine spawnSync, event appends and tendercli SyncBoardIfOwed actually start?"
  - "internal/tendercli tests: does a test cover the narrowed skip of another pair's push, of the prime records push and of the owed read, with the narrowed environment set?"
  - "internal/tenderengine resume.go spawnOwed and report.go Deps PushPair and PushPrimeRecords docs: do they state that a seam may return ErrSpawnSkipped, which the lift records in neither SpawnFailed nor the other list?"
---
