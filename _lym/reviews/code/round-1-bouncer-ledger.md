---
round: 1
ledger:
  - key: binary-check-cuts-trim-in-flight
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: locate-failure-reported-as-empty-path-trim
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tick-doc-overstates-trim-every-tick
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-omits-dobby-trim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: beam-landings-do-not-mark-trim-due
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: blast-radius-names-less-than-change-breaks
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1, first review of the prime dobby's build cache trim.
One gating finding: the loop's binary check can re-exec the dobby while a trim walks the cache, after the trim's start is recorded and the landing mark cleared.
The remaining five are LOW: an error message that claims a trim of an empty path, two doc claims that overstate the trim's tick position, an overview that omits the duty, beam landings that never mark a trim due, and a blast radius that names too little.
