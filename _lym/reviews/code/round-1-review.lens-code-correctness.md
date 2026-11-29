```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Cases run**

- **`run`, conditional `closeStop`, step handed no attempt:** closes before the step, as before. Correct.
- **`run`, step handed an attempt that it takes (ok envelope, history grew):** `closeStop` runs after the parse and before the yield check, and the next stop opens a new identity. Correct.
- **`run`, attempt, `Step` returns an error:** no `closeStop`. `tracked`/`trackedKey` still name the awaiting stop. `handBackFailure` reads the unmoved status, so `ensureTracked` keeps the escalation's identity and class, and the hand-back is stamped and closes the attempt in `attemptClosed`. Correct, and better than before.
- **`run`, attempt, `parseDriveStop` fails:** same path as the `Step` error. Correct.
- **`run`, attempt, busy envelope:** `attemptHeld` is false, so `closeStop` runs although the attempt was never taken. Behaviour is unchanged from before, but the new comment and doc text contradict it (finding 4).
- **`run`, attempt, `SaveEnvelope` fails after a refusal:** `closeStop` was skipped, and `handBackFailure` hands back at the status stop under the open escalation. Correct.
- **`run`, resumed open attempt, then an arbiter resume:** the next pass has `attempt != ""` and `tracked` is set by `trackStop`. Correct.
- **`handBackRefusedAttempt`, status found at the same key** (the new test's case): the stop is rebuilt with that key. `ensureTracked` returns because the stop is already tracked, and the hand-back record is stamped with the identity, review-escalation and index 1. `recordHalt` counts 1 and the notice is stamped. Correct.
- **`handBackRefusedAttempt`, status found at another key:** a fresh identity is opened from `classOf` with no facts. The judged stop's identity and class are dropped, and the judged `Awaiting` entry is never named by a hand-back (finding 1).
- **`handBackRefusedAttempt`, status unreadable or absent:** hands back at the refusal envelope's empty key. There are no facts and no `settle:` stamp, and the attempt stays open for a restart (finding 2).
- **`trackUnreadableFacts`, fresh awaiting stop, eligibility read fails:** `ensureTracked` opens an identity with class "", then `trackStop` upgrades it to unnamed. The hand-back is stamped, and `CountAtRow` counts the `Awaiting` entry once through the file record. Correct.
- **`trackUnreadableFacts`, a taken-over record open at the key with an escalation class:** the class is kept and not changed. Correct.
- **`trackUnreadableFacts`, a taken-over record open at the key with class "":** the identity is kept and the class becomes unnamed. It counts once. Correct.
- **`trackUnreadableFacts`, stop moved to a new key on a later loop iteration:** a new identity opens. Correct.
- **`trackUnreadableFacts`, blocked stop whose status read fails inside `facts`:** `classOf` reads unnamed and the class holds. Correct.
- **`trackUnreadableFacts`, stop with an empty state:** `ensureTracked` returns early, and the record is closed by the preceding `closeStop`, so nothing changes. Correct.
- **`haltHandedBack` / `CountAtRow`:** entries reached through an index and entries without one are disjoint, so no stop counts twice through both. A Stuck entry counts only through the first case. An `owner-halt` or `unnamed` hand-back at an awaiting index, and a precondition halt naming an earlier `Awaiting` index, now count once where before they counted nothing. A stale-build, pause or "" class still counts nothing. Correct.
- **`openFoundStop`, unreadable record, settle record names the key** (the new row): it takes `earlier-1` with its class and nil index, and `ensureTracked` re-derives unnamed under the same identity. It counts 1. Correct.
- **`openFoundStop`, unreadable record, no record names the key** (the changed row): it opens O1 (unnamed, entryless), and the step's stop opens O2, so the count is 2. That matches the readable record path where no stop is open (`TestGoDriver_HaltCountCountsEarlierStops`, third row). Correct.
- **`openFoundStop`, unreadable record, newest record at a recurring key belongs to the previous stop** (a failed key after a lym re-step, with the driver killed before `trackStop`): the found stop takes the earlier identity and is undercounted (finding 3, which the summary acknowledges).
- **`openFoundStop`, unreadable record and unreadable settle records:** it opens nothing before the step, but the hand-back's `ensureTracked` opens a fresh identity anyway (finding 5).
- **`settledStopAt`, all records at the key have an empty `StopID`:** not named, so a new identity opens. Correct.
- **`settledStopAt`, a missing settle file:** reads as nil, so a new identity opens. Correct.

**Findings**

1. **LOW, design, `internal/sheddriver/drive.go:385-391`.** When the status read after a refusal shows another stop key, `handBackRefusedAttempt` hands back at the moved stop. `ensureTracked` (`stopidentity.go:139-153`) then opens a fresh identity with the class it reads without facts. The doc comment claims the hand-back "keeps the identity and class of the stop the arbiter judged", but that holds only while the status is unmoved, and the judged `Awaiting` entry is then never counted.
   - Evidence: `drive.go:379`, `drive.go:388-389`, `stopidentity.go:141-152`.
2. **LOW, design, `internal/sheddriver/drive.go:384-387`.** On an unreadable or absent status, the refused attempt is handed back at the refusal envelope's empty stop key. `ensureTracked` skips it because its state is empty. The `stamped` and `recordHalt` key checks fail, so item 1's outputs (recorded facts, a `settle:` stamp, the counted `Awaiting` entry) are all missing. The hand-back record also names no key, so `attemptClosed` (`drive.go:904-917`) leaves the arbiter attempt open, and a restarted driver resumes the attempt that was just refused. The record already holds the judged stop open at its key and could stand in for the missing status.
   - Evidence: `drive.go:384-391`, `stopidentity.go:141`, `stopidentity.go:232`, `stopidentity.go:253`.
3. **LOW, design, `internal/sheddriver/stopidentity.go:195-206`.** `settledStopAt` takes the newest settle record at the key whatever its action. A failed stop key recurs across a lym re-step because history length does not grow. If the driver dies between the step and `trackStop`, the found stop takes the re-stepped stop's identity, and an entryless halt counts once instead of twice. The summary's design decisions acknowledge this window.
   - Evidence: `stopidentity.go:200-203`, `stopcount.go:42-44`.
4. **LOW, consistency, `internal/sheddriver/drive.go:318-319` and `internal/sheddriver/doc.go:81-82`.** The comment and doc say a step handed an attempt "closes it only once the step took the attempt". A busy envelope never takes the attempt, yet line 333 closes the stop, because `attemptRefused` is false whenever `attemptHeld` is false.
   - Evidence: `drive.go:331-335`.
5. **LOW, design, `internal/sheddriver/stopidentity.go:176-181` (doc at 160-162).** When both the stop record and the settle records are unreadable, `openFoundStop` opens nothing and only logs. A resumed attempt or a refused blocked start then reaches `handBackAs` → `ensureTracked`, which opens a fresh identity (`stopidentity.go:152`) and `saveStops` overwrites the corrupt record. The doc's "none when the settle records are unreadable too" therefore does not hold at the hand-back. The fresh identity can count beside an earlier one once the settle records read again, and the hand-back report does not name the unreadable record, which is item 3's alternative.
   - Evidence: `stopidentity.go:177-180`, `stopidentity.go:139-153`, `drive.go:1192-1195`.

**Tool calls**

- `grep "Judged"` in `drivehandback.go`: to see what `h.Judged` turning true on a refused hand-back changes, since the manifest did not include `drivehandback.go`.
- `sed -n 60,100p drivehandback.go`: to read the `judgedBlocked` notice rule, for the same reason.
