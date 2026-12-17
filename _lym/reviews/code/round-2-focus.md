---
round: 2
focus:
  - "internal/runpusher/parent.go (unrecordedBlockers) with internal/runpusher/parentseams.go (RunPastFinalize, RunLanding): the ledger entry, the past-Finalize state, the run status and the two lock probes are read at separate moments, and internal/landingshed/finalize.go writes the landing record inside the Finalize row before the status turns done. Can a run that is landing, or that finishes during a pass, still get a push refusal recorded, and can a halted run or a dead driver still be refused as intended?"
  - "internal/runpusher/parentseams.go (the live RunLanding seam) and the tests of internal/runpusher: do tests run the real seam across the status state, the run id segment of the driver and run lock paths, held and free locks and an absent lock directory, and would each test fail if the behaviour it names broke?"
---
