---
round: 1
entries:
  - key: weaver-attempts-share-reused-strand-name
    status: closed
    finding: F1
    reason: "a064a4b9d: weaverAgents now picks via attemptSession the earliest unused same-named session started within the attempt's BeganAt window up to the next attempt's, and the test fixture shares one name across batches 1, 3 and 4 attempts."
  - key: new-tests-stand-in-for-other-modules
    status: closed
    finding: F2
    reason: "a064a4b9d: one table test TestImplementerAgents builds battencli's own sessionFigures, round-trips state through weaverengine and websterengine SaveState/LoadState, and the countingTranscripts fake and its cache test are gone."
---
