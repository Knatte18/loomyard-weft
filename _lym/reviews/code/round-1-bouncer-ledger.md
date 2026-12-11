---
round: 1
ledger:
    - key: child-stat-before-derivation-resume-race
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: halted-exemption-trusts-stale-child
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: child-freshness-comment-overclaims
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: child-stat-error-aborts-listing-tick
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised four findings, all open.

The main one is in `dobbyRunViews`: taking the child status time ahead of the derivation closes the race where a child blocks during the listing, but opens the mirror race where a child resumes during it, so a running run can be told as stopped over its old blocked child.

The other three: the halted exemption in `watchStop` can rest on a stale child part and hide a real stop; the new comments claim a child freshness the code does not keep; and a failed child stat now aborts the whole listing tick instead of leaving that one run out.
