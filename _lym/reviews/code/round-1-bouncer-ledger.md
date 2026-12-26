---
round: 1
ledger:
  - key: pick-during-program-dropped-early
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: undecodable-host-cpus-blocks-reports
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pick-during-program-lifts-slot-limit
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: stale-cpu-sets-after-killed-feed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: closed-window-stops-farm-late
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: absent-slice-reads-parent-cpus
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: reexec-loses-terminal-mode
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: escape-sequence-digits-typed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: lowered-wording-when-cpus-only-moved
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gaming-verb-silent-on-override
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: comments-describe-earlier-behaviour
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: refusals-name-gaming-mode-alone
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (first round): the diff builds what the three added decisions ask for, and no PATTERN entry is broken.

Two gating items are open.
A count picked while a listed program runs does not last until the program ends, because the override lives in state that each report writes anew.
A `host-cpus.json` that does not decode stops reports, changes and the view, and nothing replaces it.

Whether a pick during a program should also lift gaming mode's slot limit is an open choice.
The other items are local corrections in the Windows script, the share view, the terminal handling, the `lym peer gaming` verb and comments.
The review rejected a test stand-in concern about `lymnet/testkit/farmkit/hostcpus.go`.
The Windows script was read as code and never run.
