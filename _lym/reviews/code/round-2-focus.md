---
round: 2
focus:
  - "internal/sheddriver/stopidentity.go (classOf, countsAsHalt) and stopcount.go (CountAtRow): for each drive action, including a hand-over to a newer build of a failed or blocked stop, which class does the stop and its settle record get, and does it count as a halt exactly as the board entry's list of waits says?"
  - "internal/sheddriver/stopidentity.go (haltEntryIndex, recordHalt) against every StateBlocked persist in internal/shedengine, including the precondition-unmet halt in run.go that leaves the history unchanged: do the four halt facts land only on the entry of the stop they describe, and does each stop count exactly once?"
  - "internal/sheddriver/stopidentity.go (ensureTracked, trackStop, openFoundStop, loadStops) and drive.go (closeStop before Step, the refused-attempt branch, the resumeOpenAttempt and facts() error paths): across a restart, a refused arbiter attempt and an unreadable stop record, does one stop keep one identity, one halt key and its recorded class?"
  - "internal/battencli/drive.go (battenHandBackNotice) and internal/battenshed/rownotice.go (RowStopNotice, HandBackNotice and its marker): does every batten hand-back notice, at Land, Worktree-Teardown and other rows, carry the class, settle, halts_at_row and halt stamps, including a second stop that left no history entry?"
  - "internal/reportengine/timingstops.go (matchChildRecords, settlerOf): how does a settle record with the opened action affect which record a stop is matched to?"
  - "Tests in internal/sheddriver and internal/loomcli: is each class branch of classOf, the loom arbiter seam's BudgetEscalation read, the effect of a wake past wakeRestartGap on the halt count, and each stop-record failure path pinned by a test whose expected values are independent of the code under test?"
  - "_lym/landing/summary.md: do the Merge danger blast radius and the claim about stamps on notices match what the diff changes and does?"
  - "internal/shedrun/stoprecord.go (HaltKey): does the key's composition match what the board entry exports?"
---
