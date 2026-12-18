---
round: 1
ledger:
    - key: lym-child-end-not-logged
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: record-write-cannot-replace-undecodable
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: sweep-reruns-lasting-refusal
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: lym-child-no-time-bound
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: record-write-failure-stop-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: unlisted-non-prime-non-beam-refusal
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: refused-line-contradictory-asks
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: duplicate-slugs-accepted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: stencil-header-names-removed-function
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: relay-comments-say-fingerprint
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-blast-radius-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-overstates-sweep-refusal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: redundant-second-start-subtest
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: comments-name-old-triagereleases
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: no-note-way-forward-omits-channel
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised 15 findings, all open.
The gating ones concern the new path that runs a `lym` child (its end is not logged and it has no time bound), the triage record write over an undecodable file, the sweep step re-running a lastingly refused start, and a lost test of the stop after a failed record write.
The rest are a parent decision on an extra refusal, two small behaviour gaps, and comment, summary and test-economy items.
