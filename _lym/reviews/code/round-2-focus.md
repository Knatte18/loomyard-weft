---
round: 2
focus:
  - "In pattern/PATTERN-fabric-boundary.md, the bullet on primitives outside the gate: check each category it names against every executor in internal/fabricengine/destroy.go. Does any sentence cover an executor that runs checkPathRequest, such as updateRemoteBranch, resetHardTo, resetKeepUnderArchive, cherryPickOnto, dropTakeoverEntryAndReplayOnto, resetWeftToIntegrated, restoreMovePathsToHead, ResetParentToOrigin or DropLocal?"
  - "Same bullet: does every ungated primitive in internal/fabricengine/destroy.go fall in a named category and meet a named guard? Include WriteTentFile (called from websterengine/state.go and hostmerge.go writeTentJSON), removeStageIndex (called from hostgit.go copyIndex) and deleteLocalRef (called from landing.go)."
  - "Doc comments of the ungated primitives in internal/fabricengine/destroy.go, among them removeStageIndex, removeTentFile, unstageTree and removeStageDir: does each name a guard, and does every caller hold it? Include the call of unstageTree from createWeftWorktreeDroppingRuns in forkrecords.go and the call of removeStageDir from the failed-lock path of makeStageDir in hostgit.go. Does the change description in _lym/landing/summary.md match what the doc comments say?"
  - "Do internal/fabricengine/doc.go (the sentence on what each destroy.go executor checks) and pattern/PATTERN-fabric-core.md agree with the gate scope that pattern/PATTERN-fabric-boundary.md now states?"
---

The focus covers the accuracy of the new bullet, the guards it relies on and the other texts that describe the same executors.
