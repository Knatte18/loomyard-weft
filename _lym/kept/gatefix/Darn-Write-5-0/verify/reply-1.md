Both failures are fixed; `lym gate test --gate darn-write` passed afterwards.

- Comment wrapping in `internal/battencli/dobbyreads.go` (the three listed lines): rewritten one sentence per line (commit `bcd17c139`).
- `TestCLIForm_EveryCommand`, found by the gate once the wrapping was fixed: the `lym beam status` Long was 2376 bytes against a cap of 2000.
  The detail moved into the `# status` section of the `internal/beamcli` package doc, and the Long was shortened (commit `2c2340495`).

Nothing was left unfixed.
