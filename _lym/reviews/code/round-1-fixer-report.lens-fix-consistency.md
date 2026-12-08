```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: checking that the F1 trailer commit agrees with the changed code, the description and its callers.

No findings.

- The trailer lines name the only two callers of `farmRunOf`: `internal/gatecli/farmdotnetumask_integration_linux_test.go:29` and `internal/gatecli/farmdotnet_integration_linux_test.go:331`. No twin call site was left out.
- What the trailers say was loosened (a verdict from the rerun on this machine after a farm attempt with `RunnerCrash` set) agrees with the helper's doc comment and with `_lym/landing/summary.md:9-10, 26-29`.
- The cause the trailers give (`0x80131506`, and the same crash off the farm in `TestGateRedFirst_Dotnet`) agrees with `_lym/landing/summary.md:17-19`.

I created no throwaway repository.

Tool calls:
- One grep for `farmRunOf` callers and for the crash, host and loosening text in `_lym/landing/summary.md`. My context did not hold the full caller list or the change description.
