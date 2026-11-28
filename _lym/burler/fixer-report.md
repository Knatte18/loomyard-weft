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
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed
---

# Fixer report, round 1

Every finding is fixed.

## Verification

`lym gate test --tier 0 --tier 1` over `internal/boardcli`, `internal/boardserve`, `internal/boardengine`, `internal/vscode`, `internal/fabricengine` and `cmd/lym` passed with no failure.
The run's logs show the new and changed tests of F12, F16, F17, F19, F20, F21 and F22 passing, not skipped.

The page script changes (F3, F4, F5, F6, F13, F14 and the page half of F15) are verified by reading alone.
The repository has no test that runs the script, and `node` is not installed, so it was not parse-checked either.
`opener_windows.go` was not compiled for Windows; its F1 change is the same as the Linux one.

## What changed

- F1: both openers log the opener's exit before sending it.
- F2: `bareLymCommand` and `tasksVersion` in `internal/vscode/config.go`.
- F3: an action advances an edit form's revision only when the form was filled from the entry the action was sent against.
- F4: a selected project that left the board stays as a `(gone)` option.
- F5: dependency handles resolve against projects too.
  The bound the finding names does not occur: a done project counts as a met dependency (`internal/boardengine/dependency.go`, `metBelow`), so an unmet project is open and in `view.Projects`.
- F6: only a write's 409, 413 and 422 are answers, so a refused read is retried.
  The `follow` loop's now-unreachable refusal branch is removed.
- F7: the spawned server's stdout goes to the log beside its stderr.
- F8: the write route refuses a create of any kind but task or note, with a test row.
- F9: the two comment lines are deleted.
- F10: the test helper's POSTs carry the server's own `Origin`.
- F11: a stale promote row.
- F12: the serve scenario asserts the server's `runproc` registration.
- F13: the fresh panel shows the project and, for a task, what it waits on.
- F14: a refusal of a removed entry goes to the page's notice.
- F15: edit, create and promote answer the record warning as `warning`, which the page shows; the package doc says so.
  No test asserts the new `warning` key.
- F16: a lock holder that goes away mid-wait is replaced by one started server, with a `TestRunOpen` case.
- F17: a subtest serves a decision file and a project's design file.
- F18: `default-src` and `connect-src` are asserted.
- F19, F20: assertions added to the two lifecycle tests.
- F21: `openerCap` extracted and tested.
- F22: the unverified fact, how to make the anchor read fail.
  An anchor already unusable when the regeneration starts drops the beam from the listing (`hubWorkspaceFolders` skips a pair that does not resolve).
  The test therefore writes an unusable anchor from the content hook, which runs after the listing and before the beam's file is built.
- F23: the skill's rule names `board-data.js` and `board.html`.
- F24: `create` clears the request's revision.
- F25, F26: comments corrected.

## Disputed

None.

## Deferred

None.

## Rulings

None.
