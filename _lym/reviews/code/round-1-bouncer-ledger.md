---
round: 1
ledger:
    - key: nested-start-hidden-login-file
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: research-preamble-stale
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: outdated-policy-tmpdir-no-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: door-called-two-way
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
---
Round 1 is the first round, so there is no earlier ledger. It raised four findings:

- F1, `nested-start-hidden-login-file`: a nested start inside a tent is refused because `login_file` names a file the private home hides.
- F2, `research-preamble-stale`: the research preamble and index entry still say nothing has acted on the study.
- F3, `outdated-policy-tmpdir-no-way-forward`: an old hub policy that still declares `tmpdir` gets tenter's bare refusal instead of lym's way forward.
- F4, `door-called-two-way`: the change description says two-way where it should say one-way.
