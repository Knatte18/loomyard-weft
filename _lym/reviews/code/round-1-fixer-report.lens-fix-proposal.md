```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals as carried out (F1, F2, F3's truncate part, F4, F5).

no findings

The cases I tried did not break a proposal:
- **F1, duplicate crate names in a lease:** these would now fail the link step. The hub's crate reader dedups by name and version, and `farmDependencies` skips an extra that equals the hub's own language.
- **F1, follow-up runs:** they keep the same lease list, and each run's temp directory is fresh.

Tool calls:
1. Grepped `internal` and `cmd` for where lease `Dependencies` are built. My context didn't show the caller side.
2. Read `farmDependencies` and the lease request construction in `internal/gatecli/farmchoice.go`. My context didn't include that file.

I created no throwaway repository.
