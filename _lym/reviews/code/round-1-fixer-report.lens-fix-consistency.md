```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- The test's `want` literal matches the `Skipf` text at `internal/testkit/lymbin/farm_linux.go:128` once `newuidmapProgram` and `newgidmapProgram` expand to "newuidmap" and "newgidmap" (`farm_linux.go:41-42`).
- The `StartRootFarm` doc comment already names the no_new_privs skip, so it agrees with the new test and with the updated doc comment in `internal/gatecli/farmdotnetrootmode_integration_linux_test.go`.
- No other test doc comment in the repo lists `StartRootFarm`'s skip conditions, so no sibling comment was left stale.

Calls:
1. Read `farm_linux.go` lines 100-121 and grepped the program constants, to check the `StartRootFarm` doc comment and the constant values. My context held only lines 120-131.
2. Grepped test files for "subordinate range", to find sibling skip lists. Nothing in my context covered other tests.

No throwaway repositories created.
