---
round: 1
ledger:
    - key: ref-read-after-release-redecodes-index
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: gate-front-release-untested
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: dobby-pusher-working-memory-not-cut
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: heap-reports-never-swept
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: change-description-unmeasured-claims
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: heap-test-second-case-starts-with-index-live
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: comments-describe-old-index-lifetime
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: waiting-annotation-doc-omits-signal
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, with eight findings, all open.

The central one is that the release of the pack index does not hold for a process that polls a ref or the config: the next such read decodes the index again and arms no release.
The same change also lacks a test on the gate front's release, leaves the dobby's and the board pusher's working peak uncut, leaves heap reports outside the trace retention sweep, and describes costs and attributions that were not measured.
The rest are a loose test bound and stale or incomplete comments.
