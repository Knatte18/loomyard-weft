---
round: 1
ledger:
    - key: intake-prompt-restates-outside-text-rule
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: fragment-exempts-lym-output-and-trusted-github-text
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: guard-line-continuation-comment-read
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: trusted-list-holds-agent-and-quoted-text
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: sampler-pr-comments-always-refuses
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: fresh-subagents-lack-outside-text-rule
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: security-doc-open-risks-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: pending-review-listed-as-trusted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: line-comment-loses-thread-and-old-line
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: trusted-logins-descriptions-name-only-intake
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: denypublish-comments-describe-old-guard
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round. The review found all three goal points built (the author check in code, the shared fragment, the `docs/security.md` rewrite).
The open items cluster in three places: the wording and reach of the outside-text rule, the publish guard with the `pr-comments` verb it steers to, and descriptions that lag behind the change.
The review marks parts of the guard, sampler and pending-review fixes as unverified.
