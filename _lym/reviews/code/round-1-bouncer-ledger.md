---
round: 1
ledger:
    - key: tented-driver-shed-step-not-brokered
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tented-shuttle-open-empty-prompt-refused
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: failed-brokered-start-reads-as-success
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: tented-arbiter-reads-nonexistent-attempt-zero
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tented-step-stop-ends-no-strand
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: brokered-stop-of-removed-strand-errors
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: config-key-literal-in-no-daemon-reason
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: tmux-test-gated-step-never-reaches-broker
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: failed-tented-step-exits-zero
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: not-ready-brokered-start-loses-outcome
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: host-runner-waits-on-unawaited-session
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: no-output-start-joins-another-session
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: brokered-handle-rundir-is-runs-root
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tented-resume-drops-why
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: join-list-failure-names-no-run
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: finished-run-listed-as-ended-without-result
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: reconnected-parent-post-empty-receiver
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: tented-run-envelope-loses-identity-fields
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: broker-exchange-has-no-timer
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: tmux-test-parent-and-sibling-asserts-missing
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: pattern-background-wrong-verb-name
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: orchlive-doc-comment-omits-tent-reading
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stale-in-process-wiring-comments
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.

The gating findings cluster in the brokered path:

- Verb routing and admission inside a tent: the driver's step, `shuttle open`, the arbiter.
- How the brokered runner reports and ends runs and strands: failed start, step stop, stop of a removed strand, run directory.
- How the host runner serves a brokered start: not-ready, unawaited and no-output sessions.
- Tented loom verbs' answers: the step exit code and the resume reason.

The remaining one gating finding is a config key written as a literal.
Several proposed fixes carry parts the review marks as unverified, among them the arbiter envelope shape, the sentinel's callers and whether a tent can record a settlement.
