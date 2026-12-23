---
round: 2
focus:
  - "In `resumeOpenAttempt` and `attemptClosed` (internal/sheddriver/drive.go), settle whether a driver restarted while a second arbiter attempt runs at one stop key, after the first attempt at that key was handed back, waits on the running attempt. The spawn record is appended only after `Judge` returns. Check that the answer agrees with how `Call.Settle` in internal/shedarbiter tests an attempt by its own `SpawnedAt`, and that the tackler attempt is judged the same way."
  - "Settle whether a run seeded with `driver: llm`, which parks through the `park` branch of `commitRecordsCmd` (internal/loomcli/commitrecords.go), can get an earlier attempt's verdict and question at a later stop of the same key. If the park path now writes a hand-back record, check that the Go driver's hand-over, which also calls `commitAndPark`, still leaves the attempt open, and how the stop-identity code in internal/sheddriver/stopidentity.go reads a newest record with no StopID."
  - "In `HoldReading` (internal/arbiterstop/holdreading.go), settle whether an attempt already handed to the run's parent can end batten's notice hold for a later stop at the same key before its fresh arbiter has judged."
  - "In `reportFor` and `handBackFailure` (internal/sheddriver), settle what reason the stop notice carries when the status does not read, or a step fails to run over a status that still reads running."
---

The review covers `git diff beaa9576c32ec968c5a065c15314902948b10834..HEAD`.
