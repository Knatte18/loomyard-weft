```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: no findings.

I found no member of the sets in F2, F3, F6, F8, F9 and F10 that the fix left uncovered.

- **F10:** a search for "one run", "its run" and "the run's end" across `internal/farmlisten`, `internal/gateslot/farm*.go` and `docs/gate-farm.md` found no other stale per-run header. `farmlisten/doc.go:64` already says a lease's runs follow one after another. The `farmlisten/socket.go:102` and `farmlisten/drain.go` hits are per-run by nature.
- **F2 and F3:** `internal/gatecli/doc.go` and `docs/*.md` hold no other line on the wildcard host, "every address" or the re-run taking slots on this machine. Lines 415, 468 and 476 now agree with `pickListenAddress` and `farmCandidates`.
- **F6:** the only `release:` closures and `endRun` callers in `internal/farmserve` are the `connection.go` closure and the one test closure, and both now use the `emptied` form.
- **F8:** the only `maxPackBytes` or `MaxPackBytes` uses in `internal/farmserve` and `internal/gatecli` are the ones the fixer changed. No leftover constant remains.
- **F9:** `runFarmAttempt` is called three times (`farmroute.go:195` and `:231`, and a test); the re-run is the only caller that wraps the lease, and the first attempt correctly uses the unwrapped lease.

Calls and throwaway repositories:
1. One Bash call combining four greps (F10 headers, F2/F3 doc lines, F6/F8 symbol uses, F9 call sites). My context did not show those repository-wide sets.
2. I created no throwaway repository.
