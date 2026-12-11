```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed code (the started-line assertion in `TestGateTest_UnsetDirFollowsTheAnchor` and the reworded `Refused` docs).

no findings

- **Assertion:** the test reads `g.stdout`, where the helper writes both streams (`clihelp.ExecuteIn`). The shared build prints no started line, so the expected runs are `tier0`, `tier2` and `tier6`. With `request.goNotices = cfg.GoExtras()` removed, the gate run showed the test failing with `[]`.
- **Docs:** the four comment changes match `hardenLiveRun`'s branches (passed, started line present, `ok:false` envelope). No signature or behaviour changed.
- **Not raised:** "such a call halted before any tier ran" is slightly loose if a later command step of a tier refuses after an earlier one ran (`runInvocations` in `internal/gatecli/tierrun.go`), since that run prints no started line. It is a narrow corner, and `hardenLiveRun`'s doc already made the same claim before this fix.

No throwaway repository created.

Tool calls:
- `grep` for `refusal:` in `internal/gatecli`: my context lacked where a tier result is refused, which the Go-hub sentence depends on.
- `Read` of `internal/gatecli/tierrun.go:205-294`: my context lacked whether a refusal can follow a command that ran.
- `grep` of `runInvocations` in `internal/gatecli/tierrun.go`: my context lacked its refusal paths.
