---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
---

# Fixer report

## Changes

- F1, F8, F18: `watchBoard` keeps wakes at least `watchBaseWait` apart and holds an earlier one through `opts.After`.
  `PATTERN-daemon-wakeups` says so.
  New `TestRun` rows pin the shared held wake and the 1s, 2s, 4s, 8s, 8s, reset schedule.
  Existing rows also assert the wrong-token probe refusal and the refused connection during drain.
- F2: the Host check uses `loopbackAddress`; `runTaskCommand` and `bareLymCommand` replace the repeated literals.
- F3, F11, F12: `board.html` moves a draft's revision only when it matched the sent one, and takes the entry's kind.
  It shows the message of a removed entry with no draft, and counts the retry minute from the first failure.
- F5: a create takes kind task or note only.
  An edit asks the stored entry's kind, so a done project is refused too.
- F13: the success answer carries `warning`, and the page shows it on the entry.
- F10, F17: new rows in `server_test.go`; the fixture gained a project, a decision record and the sketch type label.
- F4: `spawnServer` sends stdout to the log.
  `TestBoardServeScenario` makes a spawned serve fail and reads the reason from the log; this waits out the 15s start bound once.
- F9: the scenario asserts the launcher key, the log's first line and the process record.
  The cap choice moved into `openerCap`, which has its own test.
- F14: `runOpen` spawns once when the lock falls free mid-wait, with a new bound.
- F7, F22: added the refused-token row and deleted the redundant subtest.
- F6: `board.html` is pinned to LF.
- F15: the overview's board passage names the two verbs and the two rendered files.
- F16: both comments in `internal/runproc/end.go` name the spared roles and say the board server is ended.
- F19, F20, F21: the coverage rows the review asked for.
  F21 plants a directory at the beam's anchor marker from inside the content hook, after the pairs are listed.

## Verification

- `lym gate test` tier0 on the six changed Go packages: 2199 passed, 0 failed, 456 skipped.
- `lym gate test --tier 1`, filtered to `TestBoardServeScenario` and `TestRegenerateHubWorkspace`: 32 passed, 0 failed.
- The `board.html` script changes (F3, F11, F12, the F13 display) were not run or syntax-checked:
  no test executes the page's script, and no `node` is on the path.

## Disputed

None.

## Deferred

None.

## Rulings

None.
