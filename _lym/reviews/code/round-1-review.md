---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/pushsummary.go#owedSince
    summary: owedSince still prefers FirstOwed over older standing landings, so once a landed push moves FirstOwed past a standing landing the dobby's owed-since line reports a later time than the sync field counts from
    fix: "In internal/dobbyengine/pushsummary.go, make owedSince return the earliest non-zero time among entry.FirstOwed and the At of every entry.Landings element, matching what pushledger.SyncStatus takes for the same entry (zero when all are zero). Rewrite its doc comment to say it returns when the oldest work the entry's push still owes became owed: the earlier of its first-owed time and its oldest landing. The caller in summarisePushes and owedLine need no change."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Merge danger"
    summary: the change description calls the door two-way, but the diff stops writing clear.json, a record a pre-change lym binary still reads for the sync field, and its blast radius names one package where the diff also changes what runpusher writes and what the dobby summary and status bar read
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to **Door:** one-way (a pre-change binary, still running or reverted to, reads a clear.json no code updates any more, so its sync field counts from a stale time), and change the blast-radius line to **Blast radius:** pushes. Neither line takes added prose. Validate with lym loom validate-description."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/dirs.go:100
    summary: the PushLedgerDirName doc still says the ledger directory holds the time the hub last had nothing owed, a file the diff stopped writing and no code reads
    fix: "In internal/lymdirs/dirs.go, rewrite line 100 to: // It holds one entry per push target, the ledger lock and the hub's last milestone."
---

### [MEDIUM] The dobby's owed-since time disagrees with the sync field after a landed push

**Location:** `internal/dobbyengine/pushsummary.go#owedSince`

**Issue:** `owedSince` returns `entry.FirstOwed` whenever it is non-zero, and falls back to `entry.Landings[0].At` only when it is zero (`pushsummary.go:227-231`).
The diff makes `recordAttempt` set `FirstOwed = attemptedAt` on every landed push (`internal/runpusher/run.go:620`).
A landed push of the landing target can leave its landings standing: `pushUntilLevel` handles exactly that case through `onMark`, `len(after.Landings) > 0 && slices.Equal(before.Landings, after.Landings)` after `pushErr == nil`.
The entry then holds landings older than its new `FirstOwed`.
`SyncStatus` counts from the earliest of both (`internal/pushledger/syncstatus.go`, the new loop over `entry.Landings`), but the dobby summary's line reads "owed since" the later time.
Before the diff `FirstOwed` only moved on a fresh owed period, so this gap was narrower; the new `FirstOwed` doc in `internal/pushledger/ledger.go:52` now says it dates the oldest work "or earlier", which `owedSince` contradicts when landings are older.

### [MEDIUM] The merge-danger call misses the retired record and the reach of the change

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The section reads `**Door:** two-way` and `**Blast radius:** pushledger`.
The diff removes the `clear.json` write from `pushledger.Update` and deletes `LastClear` (`internal/pushledger/ledger.go`).
A lym binary built before this change reads that file for the sync field.
That covers an old watchdog still running after the install and a build reverted to.
Its field would count from whatever time the file last held, which on a busy hub only gets staler, since such a binary writes the file only when the hub goes from nothing owed to something owed.
The rubric's merge-danger bullet makes a two-way call a finding when the diff changes a record another binary reads.
The diff also changes what `runpusher` writes to every entry's `first_owed` (`run.go:620`), which the dobby push summary and the status bar read, so `pushledger` names less than the diff can break.

### [LOW] The ledger directory's doc still names the clear time

**Location:** `internal/lymdirs/dirs.go:100`

**Issue:** The doc of `PushLedgerDirName` reads "It holds one entry per push target, the ledger lock and the time the hub last had nothing owed."
The diff stops writing that file and drops every reader. The focus directive names this file, and the diff leaves its doc false.

## Rejected

- code-correctness finding 1 (`recordAttempt` moving `FirstOwed` on a landing target whose attempt pushed nothing): the case cannot happen.
  The landing target reads as ahead only through ledger landings, hand-overs, dropped runs whose commit stands, or `fabricengine.UnsettledLandings` (`internal/runpusher/targetreads.go:28-55`).
  Each of the first three makes `hasParentWork` true, so `settleParent` runs.
  `UnsettledLandings` drops every run that is done (`internal/fabricengine/landing.go:151-161`), so an unsettled landing has a run that is not done, which makes `hasParentWork` true through its `LandingCommits` loop (`internal/runpusher/parent.go:681-697`).
  `hasParentWork` is therefore never false while the target reads ahead. I assumed `deps.Parent.LandingCommits` reads the same landing commits as `fabricengine.LandingCommits` but did not read its wiring.

## Focus verdicts

- `recordAttempt` and its callers: correct for every target kind.
  A board push (`PusherSync`) commits dirty files and then pushes.
  A records push sends the run branch's tip.
  A parent or landing push that is held returns `errParentRefused`, and one that leaves a landing unsettled returns an owed error; both return before `recordAttempt` writes anything.
  So a nil result means every commit made before `attemptedAt` went, or origin already held it.
  The new `FirstOwed` can come a few seconds early, which over-reports, as the summary says.
- `nextDue` reads the same values as before: after a landed push `FirstOwed` equals `LastAttempt`, so the milestone test and the max-age base are unchanged.
  `owedSince` disagrees with `SyncStatus` (F1).
  The dobby's push period still only moves earlier (`period == nil || since.Before(period.Since)`), so a board that keeps landing pushes while staying owed still opens and posts one summary after the threshold.
  The goal names only the sync field, so that is not a finding here.
- Push paths outside `recordAttempt`: `boardengine.Sync` removes the entry once the board is level, through `SettleOwedPush`.
  A `Sync` that ends with the board still ahead leaves `FirstOwed` as it was, and the board pusher's next landed attempt moves it within one interval.
  The field over-reports by at most that interval and never under-reports, so this is not a defect.
- Descriptions of the clear time: every edited doc is correct; `internal/lymdirs/dirs.go:100` is stale (F3).
- Tests: `TestUpdate_KeepsTheClearTime` checked only the removed clear time.
  The held-only and dropped-only cases it carried stay checked as not owed by `TestSyncStatus`'s `HeldRecordsOnly` and `DroppedOnly` rows.
  The dropped `ARefusedTargetsEntryKeepsCounting` row seeded the same entry as a plain owed row, which `TwoOwedShowTheLongestIntervalAndTheOldestWork` and `CountsFromTheOldestOwedWorkNotFromTheLastEmptyLedger` still cover.
  The new `TestRun` row fails without the fix, since `FirstOwed` would stay at `now − 20h`.
