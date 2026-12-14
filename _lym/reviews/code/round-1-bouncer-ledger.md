---
round: 1
ledger:
    - key: raddle-filing-path-judges-no-gate-calls
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: warning-only-versus-refuse-or-reroute
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: joined-warning-kinds-suppress-new-kind
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: trailing-words-outside-code-span-clear-refused-call
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: package-doc-omits-gate-call-warning
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: board-skill-omits-gate-call-warning
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: raddle-filing-doc-comments-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: steps-warning-doc-misstates-way-forward
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gate-config-load-failure-logged-per-call
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 raised nine findings on the new warning for `lym gate test` calls the hub's gate refuses a run's agents.

- Coverage: the raddle filing board never sets the gate-call judge, so the change description's claim about the tasks a split files does not hold there.
- Behaviour: the two warning kinds are joined into one string for the new-or-changed test, and calls outside a code span take trailing words as targets.
- Open decision: whether a warning meets the goal of refusing or rerouting the call, which the review defers to the run's parent.
- Text: the package doc, the board skill and several doc comments do not describe the new warning correctly.
- Minor: a failed gate config load is logged on every judged call.
