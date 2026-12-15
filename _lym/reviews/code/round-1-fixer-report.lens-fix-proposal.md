```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I tried to break the F1 proposal and could not.
- **Same string at both ends.** `pair.go:324` writes `notice.SSH` from `cfg.Farm.SSH`, and `run.go` passes `cfg.Farm.SSH` to the check. Both come from the same hub config, so a hub that has not re-paired always matches.
- **Test destination.** `pair_integration_linux_test.go:829` asserts `cfg.Farm.SSH == destination`, so passing `destination` in the integration test matches the notice's `SSH`.
- **Empty destination.** A hub whose `cfg.Farm.SSH` is empty now never matches a notice. The notice is written only after a probe answered over SSH, so the empty-SSH case has no live notice to hide.

Throwaway repositories created: none.

Tool calls beyond context:
1. `grep` of `destination` in `pair_integration_linux_test.go` and `Farm.SSH` in `pair.go`. My context did not show whether the test's `destination` is the same value as the hub's `cfg.Farm.SSH` that `pair.go` writes into the notice.
