Fixed: every listed `TestFallbacksOverAScriptedFarm` failure in `internal/gatecli`, which had one cause.
The lease request names the tier's language row, and the test's expected request lacked `Row: "go"`.
The expectation in `farmroute_integration_linux_test.go` now holds it, committed as `fix: expect the language row in the fallback tests' lease request`.

Checks: `lym gate test --tier 1 ./internal/gatecli` and `lym gate test --gate darn-write` both passed, with no test failed.

Left: nothing.
