---
round: 3
focus:
  - "internal/gatecli/farm_integration_linux_test.go TestFarmListenAuthenticatesTheFarm: does the test drive a truncated token (\"11\") and a non-hex token (64 \"z\" characters) through the built `lym gate farm listen` and assert the refusal text 'holds no farm token; way forward: remove that file'? Is `runFarmListen`'s errors.As split between farmcore.TokenUnreadable and farmcore.TokenInvalid reached by a test, so a swap of the two fails it?"
  - "_lym/landing/summary.md: does every claim about the listen refusals and the corrupt-token cases match what TestFarmListenAuthenticatesTheFarm does in the diff?"
  - "internal/gatecli/scopes_integration_test.go, test_integration_test.go and detachfront_integration_test.go against the change description's tier1 and tier2 times: does the diff change them, and does the change description state times measured on the final commit, two runs per tier?"
  - "internal/gatecli/farmssh.go startFarmInBackground and the farm_test.go TestFarmStartDue the base held: after the diff, does any test check how StartFacts is built from the listener's state record and the start stamp, or is the loss covered by a Loosened-Check trailer in the range?"
---

The first two entries check whether the corrupt-token refusal is back.
The third checks the Goal's time targets and the change description's figures for the non-farm tests.
The fourth checks a coverage loss in the `StartFacts` wiring.
