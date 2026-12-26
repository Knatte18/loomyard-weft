---
round: 2
ledger:
  - key: pick-during-program-dropped-early
    rounds: [1]
    status: resolved
  - key: undecodable-host-cpus-blocks-reports
    rounds: [1]
    status: resolved
  - key: pick-during-program-lifts-slot-limit
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: stale-cpu-sets-after-killed-feed
    rounds: [1]
    status: resolved
  - key: closed-window-stops-farm-late
    rounds: [1]
    status: resolved
  - key: absent-slice-reads-parent-cpus
    rounds: [1]
    status: resolved
  - key: reexec-loses-terminal-mode
    rounds: [1]
    status: resolved
  - key: escape-sequence-digits-typed
    rounds: [1]
    status: resolved
  - key: lowered-wording-when-cpus-only-moved
    rounds: [1]
    status: resolved
  - key: gaming-verb-silent-on-override
    rounds: [1]
    status: resolved
  - key: comments-describe-earlier-behaviour
    rounds: [1]
    status: resolved
  - key: refusals-name-gaming-mode-alone
    rounds: [1]
    status: resolved
---

Round 1: the diff built what the added decisions ask for and broke no PATTERN entry.
It left two gating items (a picked count dropped early, an undecodable `host-cpus.json` blocking reports), one open choice on the slot limit, and local corrections.

Round 2: eleven of the twelve are resolved, with no new finding.
The open choice was ruled: keep gaming mode's slot limit while the listed program runs, also after a pick; the pick overrides gaming mode's CPUs only.
No commit of the reviewed range builds that ruling, so the key stays open.
The judge raised it from LOW to MEDIUM for that reason, and classed its fix `mechanical` because the ruling and the finding fix the result.
The Windows script has been judged by reading only, never run.
