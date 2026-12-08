---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "arm.js now records `known = workspace.windowList()` at load and takes an activated window as holder only when it is not in `fresh` and is in `known` or is no Konsole window. A new Konsole window KWin activates before windowAdded is neither, so it never becomes the holder; a window the operator focuses after the load that existed at load, or any non-Konsole window, still does. libkwin.so.6 of the installed KWin 6.6.7 holds `windowList`, `windowActivated`, `windowRemoved` and `QTimer` as exported names, and no `clientList`."
  - id: F2
    status: resolved
    answer: "The `internal/kwinplace/parentwait.go` entry is gone from `unboundedWaitFiles` and its three-line bullet from pattern/PATTERN-daemon-wakeups.md; each diff removes only those lines, so no other declared wait was dropped. A grep of the tree outside `_lym`, `.lym` and docs/research finds no reference to parentwait, awaitParent, ParentTitle, StandInAnchor or firstHubHome. Tier 0 of ./cmd/lym passes."
  - id: F3
    status: resolved
    answer: "TestAttach_RealTmux's `assertAttached` now also asserts ClientPIDs: nil before any client, `[]int{endedSession.cmd.Process.Pid}` while attached, and nil after the session is killed. startInPTY runs `e.cfg.Tmux` directly, and the test passes under `lym gate test --tier 2 ./internal/reedengine -- -run 'TestAttach_RealTmux$'`, so #{client_pid} equals that pid."
  - id: F4
    status: resolved
    answer: "The three rows TestOrchDesktop covers are dropped. AnUnlistedSessionLeavesTheWindow keeps the listing failure only orchAnchor handles, and AnOrchWindowKWinDoesNotShowLeavesTheWindow keeps the left-where-it-opened path, asserting no home, last desktop d3 and the log reason. Tier 0 of ./internal/kwinplace passes."
---

All four round-1 findings are fixed, and the fix commits raise no new BLOCKING defect on their changed hunks.

Evidence gathered this round:

- `lym gate test --tier 0 ./internal/kwinplace ./cmd/lym ./internal/reedcli ./internal/areacli`: 839 passed, 0 failed.
- `lym gate test --tier 2 ./internal/reedengine -- -run 'TestAttach_RealTmux$'`: passed.
- KWin 6.6.7's `libkwin.so.6` exports the scripting names the arm script uses: `windowList`, `windowActivated`, `windowRemoved`, `QTimer`.

## Rejected

- The change description's Tests section still says `TestFlow_PlaceCountsFromTheParentOrchWindow` covers no attached client and an orch window on every desktop, but the F4 commit dropped both rows; `TestOrchDesktop` covers them now (`NoClient`, `ATerminalOnEveryDesktop`). This is not raised as a finding: the incremental round takes only BLOCKING findings on changed hunks, and `_lym/landing/summary.md` is not in the changes file. The Finalize step that writes the description should drop those two claims.
- A Konsole window the operator opens after the arm script loads never becomes the focus holder. This is the intended cost of F1's fix, and it is confined to Konsole windows opened between the script's load and the end of its focus guard, so it is no defect.
