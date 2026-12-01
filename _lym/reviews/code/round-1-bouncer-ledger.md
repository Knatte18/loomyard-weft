---
round: 1
ledger:
    - key: server-listing-skips-pane-generation-check
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: stublisting-stands-in-for-reedengine-output
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: directory-gone-skip-path-uncovered-after-row-removal
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: unrequested-claudeengine-test-isolation-change
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: parseserverpanes-multiword-and-empty-title-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first round.

The two BLOCKING findings come from replacing the per-worktree status read with one server-wide listing.
The listing judges recorded pane ids without the generation check `Status` runs,
and its creel tests fill the listing seam with hand-written reedengine output.

The rest are a skip path that lost its test rows (with a change-description claim the review disputes),
a test-isolation edit in `claudeengine` outside the board entry,
and missing parser rows for pane titles and unparseable lines.
