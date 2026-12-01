```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: affected-set lens over the fixes for F2, F4 and F5. F1 and F3 are decision-class, so the fixer did not touch them and I did not check them.

- **F4 (non-timeout dial errors):** I searched the repo for `was not refused within`, `probeClosedPort` and `closed loopback port`. The mirrored-networking text is asserted in one place, the `AClosedPortConnectThatHangsRefuses` row. That row's dial times out, so it still takes the timeout branch. `probeClosedPort` has one caller, `ProbeMachine`. The package doc comment in `doc.go:12` and the `ProbeMachine` doc comment still hold, since a non-timeout failure is still a refusal. I found no other test or doc that depends on the old wording.
- **F2 (failing namespace probe):** The new row's `-test-read-only` flag is documented at `cmd/lymfarm/main.go:40`. Another test already uses it (`namespace_integration_linux_test.go:36`). The fixer's red-check showed the row fails when `probeNamespaces` drops its error.
- **F5 (accepted branch):** The new row's `-test-closed-port` flag is documented at `cmd/lymfarm/main.go:43`. The fixer's red-check showed the row fails when the accepted branch returns nil.

Calls made:
1. `grep -rn` for the F4 error wording and `probeClosedPort` across the repo, to find every assertion or doc on the old text that the context lacked.
