---
round: 1
ledger:
    - key: network-module-rule-third-interface
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: machine-mail-standin-take-settle-uncontracted
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: deliver-lookup-failure-final-refusal
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: link-reader-host-call-rate-uncredited
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: settle-swallows-daemon-refusals
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: link-mail-requires-slack
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: returned-then-delivered-double-notice
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unopened-link-meeting-clears-mail
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: farmwire-doc-omits-mail-frames
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: doc-comments-name-relay-only-carrier
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-danger-blast-radius-understated
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 opened eleven findings on the change that carries creel machine mail over peer links, all of them new.

- Rules: the third crossing interface (`peerservice.MachineMail`) needs a parent decision on PATTERN-network-module. The stand-in's take and settle need a contract test, or a declared exception if no test seam exists.
- Behaviour: a lookup failure becomes a final refusal, host calls on the link's reader are not credited to the rates, and settle refusals are swallowed. Two smaller faults concern a returned-then-delivered notice pair and a meeting record that turns mail off.
- Open choice: whether a link should carry mail on machines without Slack.
- Text: the farmwire doc, several doc comments and the landing summary's blast radius.
