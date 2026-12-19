---
verdict: BLOCKING
findings:
  - id: F21
    severity: BLOCKING
    class: consistency
    location: _lym/plan/05-boardengine-push-replay-flow.md:34
    summary: "Card 5 runs every row but the skip row as a parallel subtest, the rows under a stand-in board replayer and a captured process logger included, against PATTERN-test-speed's rule for process-global state; the sentence sits on an unchanged hunk and is raised because a constraint breach wins over the incremental-round limit."
    fix: "In card 5, replace the last sentence of the skip-row paragraph so that the rows that register a stand-in board replayer or capture the log (today TestBoltReplay_UnderAReplacedBoardReplayer's three steps) run as serial subtests outside the parallel group, as the skip row does, in their runInOrder order, with a comment naming the process-wide replayer registry and logger as the state they touch. Today's test states this reason at internal/boardengine/boltreplay_integration_test.go:272-273."
prior:
  - id: F1
    status: resolved
    answer: "Settled by the added entry titled 'Added after Discussion (parent, 2026-12-19): TestTriageStart keeps its six refusals as rows over its one hub'; card 12 step 3 keeps all six."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
---

All twenty round-1 findings are resolved.
One new finding stands.

Two instructions conflict on it.
The incremental round admits a new finding only on a changed hunk, and the constraints section makes every constraint breach a BLOCKING finding.
The constraint wins, as that section orders.

### [BLOCKING] Card 5 puts the replaced-replayer rows in the parallel group

**Location:** `_lym/plan/05-boardengine-push-replay-flow.md:34`

**Issue:** The card names "Bolt pulls under a replaced board replayer" among the flow's rows, then runs every row but the skip row as a parallel subtest.
Those rows swap a registration in the process-wide replayer registry and point the process logger at a buffer.
PATTERN-test-speed's background says a test calls `t.Parallel` unless it touches process-global state.
The test they replace is serial for this reason.
I found no interleaving that fails it today, since each stand-in passes other boards to the real replayer, so this is a rule breach and no demonstrated flake.

## Rejected

Seen while reading, and not raised: each sits outside this round's limit or below it.

- Card 9 says `TestJudgeRunSettingsCaller` holds what `stepProjectRunSettings` proves.
  That step sets no strand name, so none of its refusals comes from the caller check.
  Card 12 cuts only rows the judge holds, so those rows stay.
- Card 12 names run-settings refusal rows of `stepProfiles`, which has none.
- Card 3 calls `stepSyncNothingPendingSkipsPushEntirely` a step of the flow, but its list of flow steps omits that behaviour:
  a sync with nothing ahead never contacts the remote (`internal/boardengine/boardtest/sync_test.go:242`).
- Card 4's row list omits the check that the adopt hold, owners and registry land in one commit
  (`internal/boardengine/holdwrite_integration_test.go:124`).
- Card 11 says each row of `TestIntakeFlow` runs `list`, `import` or `close`.
  Its flood and outsider behaviours need `intake start`, which no other `internal/boardcli` test calls.
