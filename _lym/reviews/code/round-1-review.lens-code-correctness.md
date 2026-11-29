```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function, branch and error path the diff adds or changes on a concrete input.

**List**

- `decideDrive` new rows (`driverules.go:298-316`):
  - Budget halt with `LymSettles` true: re-step. Without it: hand-back. A status-built budget stop: correct.
  - Board claim with `BoardSync` true and `LymSettles` true: re-step plus sync. With sync but past the bound: hand-back. With `BoardSync` nil: falls to the tackler. Correct.
  - Agent failure and gate-attempts, within the bound and past it: correct.
  - A bootstrap or transport error stop on a blocked run whose newest entry is a gate-attempts Stuck: **wrong** (F1).
- `lymClassOf`:
  - Failed stop of each new transient: correct.
  - Blocked verdict stop with each cause: correct.
  - Precondition or `hand_back` stop: returns "". Correct.
  - Error stop (`OK` false) whose loop state is blocked: **wrong**, reads the halt entry's cause (F1).
- `haltCause`:
  - `HistoryLength` 0, and an index past the history: returns "". Correct.
  - Newest entry is a Stuck at another row: returns "". Correct.
  - Folded second halt, same index: keeps the cause. Correct.
  - Reroute-capped entries carry no cause (`reroute.go:49,70`). Correct.
  - A restore halt leaves no entry; it is precondition-unmet, which `lymClassOf` excludes. Correct.
- `withinLymBound`:
  - First entry-less failure, with `pending` counted: 1 halt, 0 settles, verdict lym. Correct.
  - Second failure: the first stop's id is counted entry-less, plus `pending`: 2 halts, 1 settle, verdict orch. Correct.
  - A restarted driver with the record open at the same key reuses the id, so nothing is double-counted. Correct.
  - Third failure after a resume at `LevelOn`: 3 halts, verdict operator. Correct.
- `facts` new block:
  - Blocked stop with `ReadStatus` failing: hands back as "could not read the facts". This is a new failure path for every blocked stop; acceptable.
  - Status not found: empty history. Correct.
- `settleStop` sync branch:
  - Sync succeeds: settle record, then re-step. Correct.
  - Sync fails: hand-back with the cause; the rule it quotes is misleading (F4).
- `classOf`: a bounded class keeps its class whether re-stepped or handed back. A restart via `openFoundStop` with empty facts classifies a gate-attempts stop as unnamed; the reclass in `trackStop` then fixes it. Correct.
- `CountAtRow` with go-rule re-step records that `stamped` gives the class:
  - Network-wait and reinvoke re-steps carry class "", so they count nothing. Correct.
  - A folded entry with `Repeats` 1 counts 2. Correct.
- `SetOwners` claim wrap:
  - A transport failure keeps `ErrOwnerOriginUnreachable`. Correct.
  - A held-lock deferral is wrapped. Correct.
  - A local `HasUnpushed` read error, and a non-transport push failure such as auth, are also wrapped: over-wide (F3).
- `BoardSync` wiring: the same `fabriclayout.BoardDir(location.HubPath)` the claim uses (`owner.go:50,70`). Correct.
- `shedtransient.Class` new cases, and `fixerForkError`'s `Unwrap() []error` with `errors.Is`: correct.
- `stuckCause` and `foldsInto`:
  - A non-Stuck outcome gets an empty cause. Correct.
  - Halts with different causes do not fold. Correct.
  - An old entry with no cause does not fold with a new entry that has one: harmless.
- `multillm` cause marks on the chair timeout, chair gate, writer timeout and writer gate; accept and missing outputs get none. Correct.
- Loop transient re-step combined with the driver's bound: **exceeds the bound** (F2).

**Findings**

1. **F1. MEDIUM, design.** Location: `internal/sheddriver/driverules.go` `lymClassOf`, blocked branch.
   - The blocked branch reads the halt entry's Stuck cause without checking `stop.OK`.
   - `Key().State` is the loop state (`driverules.go:173-178`). So an error stop from a re-step whose bootstrap failed is keyed `blocked`, because a bootstrap failure leaves the status unchanged. Such a stop is classed gate-attempts or agent-failure whenever the newest entry is such a halt.
   - The new rows (`driverules.go:305-316`) sit before the network row (`driverules.go:321`). So after lym's one gate-attempts re-step, a `git-transport` bootstrap failure is handed back as "past the bound". Before this diff it got an uncapped network wait.
   - Within the bound, such a failure is re-stepped with no wait and counted as lym's settle.
   - Fix: take the cause only for a verdict stop (`stop.OK`, no `Kind`), or put the network row first.
2. **F2. MEDIUM, design.** Location: `internal/shedverbs/loop.go:463-467` together with `internal/sheddriver/drive.go:318-319`.
   - Every driver `Step` runs a fresh loop, and that loop makes one immediate re-step of any transient failure before the driver sees the stop.
   - The diff makes board-claim, strand-lost and fixer-fork transient. Each stop the driver counts for them, and for agent-start, is therefore two failed starts.
   - With the table's bound of one, the producer runs four times before the hand-back. The board claim's first retry runs with no board sync.
   - The loop's retries count toward neither the halts at the row nor lym's settles. That breaks the record's bound of one and its rule that a lym retry loop never hides a repeating stop.
3. **F3. LOW, design.** Location: `internal/boardengine/ownerset.go:194-196`.
   - Every `pushOwnerCommit` error except transport is wrapped as `ErrClaimPushRefused`.
   - That includes the local `HasUnpushed` read failure (`ownerset.go:378-380`) and non-transport push rejections such as auth or permission, from `PushRecorded` at `ownerset.go:371-376`.
   - The record limits the class to a held lock or a moved ref. A board sync cannot clear these other failures, yet they get a sync and a re-step.
4. **F4. NIT, design.** Location: `internal/sheddriver/drive.go:425-427`.
   - When the board sync fails, `handBackStop` hands back under the re-step decision's rule, "within the settlement table's bound: sync the board, then re-step".
   - The stop report therefore quotes a re-step rule for a hand-back. The failure shows only in the added "could not act" line.

**Tool calls**

1. `shedengine/run.go` 350-380 and 579-630, plus the entry literals in `reroute.go`: to check which halts carry a cause and which halt appends no entry.
2. `Stop.Key` and the network row's place in `driverules.go`: to confirm an error stop's key state comes from the loop state, and the row order.
3. A grep of battencli's owner seams and of `Restep` in sheddriver: to find the claim's board dir, and whether the driver reads the loop's re-step.
4. `battencli/owner.go` 48-72: the board dir the claim write uses, to compare with the `BoardSync` dir.
