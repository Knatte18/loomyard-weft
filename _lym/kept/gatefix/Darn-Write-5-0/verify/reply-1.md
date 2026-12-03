Fixed: the wrapped, over-long comment line at `internal/gatecli/farmdotnetumask_integration_linux_test.go:19` is now one sentence per line, each under 120 characters. Committed as `fix: break the over-long comment line in the farm umask test at sentence boundaries`.

`lym gate test --gate darn-write` passed afterwards: tier1 ran 1106 tests, none failed, and tier0 ran 177, none failed.

Left: nothing.
