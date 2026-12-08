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
---

# Round 1 fixer-report

## Changes

- **F1** (`internal/kwinplace/arm.js`, commit `kwinplace: fix F1 — …`): the script records `known = workspace.windowList()` at load.
  `activated(w)` takes `w` as the holder only when it is not in `fresh` and is either in `known` or not a Konsole window.
  The unverified fact holds: `workspace.windowList()` is already called by `internal/kwinplace/apply.js:75` and `query.js:81`.
  No test runs the script inside KWin, so the change has no test.
- **F2** (commit `kwinplace: fix F2 — …`): removed `internal/kwinplace/parentwait.go` from `unboundedWaitFiles` in `cmd/lym/daemonwakeups_test.go`, and its bullet from `pattern/PATTERN-daemon-wakeups.md`.
  The tier-0 gate over `./cmd/lym` and `./internal/kwinplace` passed.
- **F3** (`internal/reedengine/attach_integration_test.go`, commit `reedengine: fix F3 — …`): `assertAttached` takes the wanted client pids and asserts `ClientPIDs()`.
  It wants none before the attach and after the kill, and `[]int{endedSession.cmd.Process.Pid}` while attached.
  The file header and the test's doc comment name the check.
  The unverified fact holds: the tier-2 run passed, so `#{client_pid}` is the pid `startInPTY` starts.
  Red-checked: with `ClientPIDs` listing `#{session_id}` in place of `#{client_pid}`, `TestAttach_RealTmux` failed with `ClientPIDs() = []; want [1921758]`.
  The break was restored and `git status` showed a clean tree.
- **F4** (`internal/kwinplace/flow_test.go`, commit `kwinplace: fix F4 — …`): dropped the rows `AClientWhoseOwnWindowShowsIt`, `NoAttachedClientLeavesTheWindow` and `AnOrchWindowOnEveryDesktopLeavesTheWindow`.
  The kept rows are unchanged: `AnOrchWindowKWinDoesNotShowLeavesTheWindow` still asserts the window stays on d3 with the "KWin shows no window" log.
  It fails once the unanchored path breaks, so no red-check was needed for dropped rows alone.
  The tier-0 gate passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW (arm.js: an operator's Konsole window opened and focused between the load and the claim no longer becomes the holder): disputed, `premise false`.
  The lens says the old code made such a window the holder.
  That held only when KWin activated it before `windowAdded`.
  In the usual order KWin adds a window first, and `added()` (`arm.js:121`) puts every new Konsole window into `fresh`, which never becomes the holder (`arm.js:49-50`, `arm.js:83` before the fix).
  The fix makes the pre-add order agree with that existing rule, so it made nothing wrong that was right.
- fix-affected-set, LOW (`sessionClientPIDs` in `internal/reedcli/placewindowchild.go:194` is still reached by no test): deferred.
  A test needs a fixture hub whose parent worktree's reed session has a real attached tmux client, a tier-2 fixture beyond this finding's fix.
  The review's focus verdict "The session the walk asks" already found the session choice correct, and the fix-check rubric does not count a single untested case as a finding unless it broke before.
  What would close it: a board note for a reedcli integration test of `sessionClientPIDs` against a hub fixture.

## Disputed

None of the review's findings.

## Deferred

None of the review's findings.
The self-check's affected-set finding is deferred above.

## Rulings

None.
