---
round: 1
ledger:
  - key: wsl-started-after-stale-running-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: host-script-failure-cause-not-named
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-private-address-exchange-succeeds
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: clock-set-back-drops-exchanges
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: feed-task-settings-lost-space
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: texts-say-feed-only-tailnet-status
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: feedwayforward-purpose-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: hostnetwork-doc-names-other-symbol
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings: one MEDIUM, four LOW and three NIT.
The review says the diff builds what the goal asks for: a farm's Windows host announces and listens on the local network for the WSL distribution.
The one gating item is the gap between the running check and the `wsl.exe` call in the host script.
The other items concern how host-side failures are reported, a clock set back, one line of the task registration and some wording.
No PowerShell is installed here, so the host scripts were judged by reading alone, and the review ran no test.
