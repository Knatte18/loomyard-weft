---
round: 1
ledger:
  - key: bare-slash-check-lets-sender-words-through
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: trust-sentence-misdescribes-inject-line
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: slack-hook-inject-match-is-dead
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blank-inject-text-is-submitted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: smoke-test-echo-assertion-split
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-omits-bare-slash-exception
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: padded-slash-command-typed-as-prose
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: journal-test-comment-claims-every-line-prefixed
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the review approves and reports that a text inject now reaches the pane under its resolved sender.
Eight findings are open, none BLOCKING.

The gating one is the unprefixed path for bare slash commands: it checks only the form of a single token, so words joined by punctuation, U+200B or U+2800 go through with no sender.
The other MEDIUM is the trust sentence every launched session gets, which describes `[creel]` lines as hook-delivered mail answered by id.

The remaining six are local: the Slack hook's inject match, blank inject text, a split smoke-test assertion, the overview entry, a padded slash command and a test comment.

The review rejected one lens finding, on assistant seats ignoring a `[creel]` line.
