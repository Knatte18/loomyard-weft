---
round: 2
focus:
  - "internal/gatecli/junit_integration_test.go and the vitest JUnit recordings with their sources.txt lines: does a contract test drive real vitest and compare what lym reads (counts, failure node names, exit code) with each recording, as PATTERN-test-stand-ins asks, and does a recording pin what vitest writes for a --passWithNoTests run that matches no test file?"
  - "scopeInvocations in internal/gatecli/tiers.go and TestPlanTierRuns with its describe helper in internal/gatecli/tiers_test.go: would a test fail if a whole, explicit-target, guard or vet invocation were marked as a narrowed share, or a narrowed one were not?"
  - "TestLoadConfig in internal/gateslot/config_test.go against the review base: are the decoded Results, Counter and TestCache values and the results trx no-{args} refusal still asserted, or is a removal named with a measured cause?"
---
