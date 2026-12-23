# Gate fixer reply

## Listed failure: settled, no code change

The refusal of the `//lym:only` marker of `TestCLIForm_EveryCommand` for the gate key `weave`
came from the hub's `gate.yaml`, which did not hold that key.
Per `ly:orch` (message #11139), the hub's `gate.yaml` now holds `weave` with the tiers and scope of `webster`.
The markers keep naming `weave`; I changed and committed nothing.
`lym gate test --gate darn-write`, run with the new key, got past the refusal.

## Left: a failure the report does not list

That run failed one test: `TestPlan_BodyFillsTheShippedStencil` in `internal/retroengine`
(`internal/retroengine/retro_test.go:243`, `Body()` does not contain `"--runs a,b "`).
I made no edits and did not investigate it.

The same run reports changed tests in `cmd/lym`, `internal/loomcli` and `internal/standalonegeom`
that `--gate darn-write` does not run; I did not run them.
It also checks no comments.
