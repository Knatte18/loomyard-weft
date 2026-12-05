---
round: 1
ledger:
    - key: report-finding3-contradicts-table
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: report-finding1-per-lookup-cost
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: report-3ms-source-misattributed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: probe-doc-omits-lym-temp-root
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-misstates-marketplace-check
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised five findings, all open.
The two gating ones are in the research report: finding 3 understates the new-binary and git figures its own table shows, and finding 1 states a per-lookup cost the mkdir and rmdir row contradicts.
Each fix text names the replacement figures, so all five are mechanical.
The other three are a misattributed source for the 3 ms figure, a probe doc that omits the lym temp root, and a change description that misplaces the marketplace check.
