---
round: 1
ledger:
    - key: nested-tmpdir-not-executable
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: claude-run-in-tent-not-refused
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: account-unreachable-claim-too-broad
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: policy-comment-standing-approval
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: empty-account-dir-not-ensured-empty
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: claudeengine-doc-old-preparation
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened six keys and none is resolved yet.

- The main one: the nested start is now accepted, but the code inside it cannot execute what it writes under its `TMPDIR`, so the gate tier still does not run. The review derived this from the grants and tenter's documentation, not from a live tented gate call, and the existing nested-start test only writes a file.
- `lym claude run` inside a tent goes on to a session whose config directory its policy does not grant.
- Two MEDIUM wording problems: the claim that nested code reaches nothing of the account (the outer proxy route still spends it), and the policy comment naming a standing approval under which every nested start is refused.
- Two LOW items: the stand-in account directory is reused and never checked for content, and the Claude engine's package doc is out of date.
