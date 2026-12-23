---
round: 2
ledger:
    - key: stalled-hosted-pusher-not-recovered
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-and-blast-radius
      rounds:
        - 1
      status: resolved
    - key: hosted-pusher-path-untested
      rounds:
        - 1
      status: resolved
    - key: push-round-window-dobby-wide
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: hosted-panic-leaves-lock-held
      rounds:
        - 1
      status: resolved
    - key: hosted-pushers-stop-after-binary-swap
      rounds:
        - 1
      status: resolved
    - key: runpusher-doc-spawn-only
      rounds:
        - 1
      status: resolved
    - key: boardengine-doc-spawn-only
      rounds:
        - 1
      status: resolved
    - key: pusher-help-rescue-alarm-line-dropped
      rounds:
        - 1
      status: resolved
    - key: run-pusher-in-process-doc-pause-hold
      rounds:
        - 1
      status: resolved
    - key: hosted-board-and-fabric-pusher-starts-still-fork
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 had ten findings (three MEDIUM, seven LOW) about hosting the pushers inside the dobby.

Round 2 has three findings.
Eight earlier keys are resolved; the binary-swap one was withdrawn after the reviewer accepted the rebuttal.
Two stay open because the arbiter's rulings, each choice (a), are not yet in the code: the reason written for a stalled hosted holder, and the `pusherCmd` RunE comment about the push round window.

The new point is BLOCKING: the board pusher, and on the review's reading the `fabricengine` push spawns, still fork a process from a hosting dobby.
It sits at the line where the round 1 boardengine doc finding was fixed, but it is a gap in behaviour, so it has its own key.
