---
round: 2
focus:
  - "internal/dobbyengine/tenterpolicy.go, watchTenterPolicy and its doc comment: when the lag read of grants.yaml fails (unreadable, unparsable or non-mapping), is the policy change line still posted, is the remembered lag kept, is the error still returned, and do the test rows in internal/dobbyengine/tenterpolicy_test.go check that behaviour?"
  - "The wording of how often the lag line posts, in internal/dobbyengine/doc.go, the header of internal/dobbyengine/tenterpolicy.go and _lym/landing/summary.md: does it agree with what the code compares against TenterPolicyState.Lag, and is doc.go still within its 1000-line cap?"
---
