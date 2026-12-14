---
round: 2
focus:
  - "The callers of readEndedSet that pass an empty floor, pushclassified.go goneEntryEnded, landing.go landingRunDone and originreconcilemoves.go readOriginEnded: which of them run under the board lock or the push lock, or on the `lym fabric pull` path, and can a slug origin's ledger never held still walk the whole ledger history there, against what the decision record asks to bound?"
  - "The choice of the ended-set walk's floor (internal/fabricengine/replay.go endedWalkFloor, or wherever it now lives, with any new function in internal/fabriccore/endedrun.go): is the deciding rule placed and tested as PATTERN-fabric-core asks, and can a slug with no created stamp, pruned from origin's ledger before the floor, read as not ended where a walk of the whole history reads it as ended?"
  - "The weft pull's ended read (internal/fabricengine/pull.go weftEndedByOrigin): if it now passes a floor, do the created stamps from weftEndedCandidates cover every slug asked about, and is the floor right when the Bolt checkout has no commits ahead of its upstream?"
  - "The paging in readEndedHistoryPage and the passing of the floor from each caller to the walk: does a test fail when either is broken?"
---
