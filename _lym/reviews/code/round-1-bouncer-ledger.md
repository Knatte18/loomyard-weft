---
round: 1
ledger:
    - key: running-fallback-claims-no-agent
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: observed-verify-case-cause-untraced
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: wait-error-multiline-splits-line
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: help-text-omits-wait-line-forms
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened every key.

- `running-fallback-claims-no-agent`: the checklist's running-row fallback says the run waits on no agent,
  but no hook input records an agent working its turn.
  The help text, a doc comment, test expectations and the change description repeat the claim.
- `observed-verify-case-cause-untraced`: the diff changes how an empty wait note or a hook error renders,
  without showing which of the two the pane got while `lym loom status` reported a verify wait.
  The `Root-Cause:` trailer describes the rendering.
- `wait-error-multiline-splits-line`: a multi-line hook error is drawn verbatim on the wait line.
- `help-text-omits-wait-line-forms`: the `checklist` help text leaves out the unreadable and resume forms.
