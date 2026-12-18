```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the round-2 fix agrees with its surroundings and covers each finding's whole set.

Sets left unchecked: none. F1 is the only set finding, and F2 has a single site.

**LOW: `missingCapabilitySkip` in `internal/gatecli/counters.go` (and the lists in its doc comment, `farmdoc.go` and `docs/gate-farm.md`) still misses three host-software skips.**
- `vitest is not in npm's local cache: ...` at `internal/gatecli/junit_integration_test.go:127`
- `npm's local cache cannot resolve the project: ...` at `lymnet/farmcaller/npmlock_integration_test.go:56`
- `cargo-nextest is not installed: ...` at `internal/gatecli/junit_integration_test.go:176`

These are the same kind of thing as the dpkg and old-git skips the fix added: a property of the host, not of every machine. None matches either pattern, so a farm peer that lacks the package cache or the subcommand leaves the test skipped with no local rerun. Whether any farm peer gives these reasons today is unverified.

`pytest is not installed for python3` is left out on purpose by the change description, so I don't count it.

The doc comment, `farmdoc.go`, `docs/gate-farm.md`, the `TestCounters` rows with their 23/23 counts, and the rewritten Cost section agree with each other. I found no other copy of the phrase list.

Tool calls used (2):
- `grep` for `SkipNow`, `missingCapabilitySkip` and `cgroup v2 path`: the parent's search covered only `Skip(` and `Skipf(`, and not other copies of the list.
- `grep` with context on `junit_integration_test.go` and `npmlock_integration_test.go`: the context showed only the skip lines, not the conditions that reach them.

I created no throwaway repositories.
