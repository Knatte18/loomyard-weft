---
round: 1
ledger:
    - key: runnermode-unaddressed
      rounds:
        - 1
      status: resolved
      class: scope
      severity: BLOCKING
      fix: mechanical
    - key: holdergone-step-passes-via-chaser
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: testarea-named-failures-open
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: smoke-providerless-unaddressed
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: no-root-cause-trailer
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: testarea-early-return-too-broad
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: inline-grace-literal
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-misstates-area-env-filter
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 (first round, no prior ledger). Eight findings are open. The BLOCKING one is that TestRunnerMode is untouched. The MEDIUM ones are a holder-gone test step that the chaser can satisfy, TestArea's failure modes that stay open, TestSmokeProviderlessHubFlows left unaddressed, and no Root-Cause trailer on the range. The LOW ones are an over-broad early return in TestArea, an inline grace literal, and a summary line that misstates the area's environment filter.
