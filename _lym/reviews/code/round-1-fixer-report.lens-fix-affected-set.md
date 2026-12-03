```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F1's set search (every configured wait and site feeding the three unbounded farm waits) and check that the fix covers every member.

Findings left unchecked: none.

no findings

- The three configured inputs are floored at one second: `TestWait` (read at `internal/gatecli/farm.go:172` and `internal/gatecli/pair.go:458`), `Options.DrainWait` in `drainWhen`, and `-test-backoff` in `serveOptions`.
- Both `-test-backoff` test sites (`farmrun_integration_linux_test.go:218`, `farm_integration_linux_test.go:274`) and every `farmWaitEnv` use take the one `farmTestWait`, now `"1s"`.
- The search showed no other sub-second value fed to these three waits. The `-test-refuse-within 100ms` at `internal/farmserve/probe_integration_linux_test.go:113` bounds a start probe's refusal and is none of the three.

Tool calls:
1. One `grep` over `cmd`, `internal`, `pattern`, `docs` and `_lym/landing` for the test wait symbols, the flag and `100ms`. My context held the parent's earlier search only from before the edits, and it did not cover `100ms` literals.
