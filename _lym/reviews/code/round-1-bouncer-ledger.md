---
round: 1
ledger:
  - key: arm-js-focus-holder-activated-before-window-added
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: deleted-parentwait-still-declared-unbounded-wait
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: client-pids-untested-against-real-tmux
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: flow-test-rows-duplicate-orch-desktop-table
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so every key opens here.
`arm-js-focus-holder-activated-before-window-added` (F1): `activated(w)` in `internal/kwinplace/arm.js` takes any window not yet in `fresh` as the holder,
so a new Konsole window KWin activates before `windowAdded` gets the focus handed back to itself.
`deleted-parentwait-still-declared-unbounded-wait` (F2): the deleted `internal/kwinplace/parentwait.go` is still listed in `cmd/lym/daemonwakeups_test.go` and in `pattern/PATTERN-daemon-wakeups.md`.
`client-pids-untested-against-real-tmux` (F3): `Engine.ClientPIDs` and `sessionClientPIDs` are reached by no test against a real tmux.
`flow-test-rows-duplicate-orch-desktop-table` (F4): rows of `TestFlow_PlaceCountsFromTheParentOrchWindow` repeat corners `TestOrchDesktop` covers.
Each finding's text names its fix, so every entry is `mechanical`.
