```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F1: `measureCallStandIn` is the only site claiming it is the no-tier call. Its only user is `internal/shuttleparity/seats.go:218`. The `gateTiersStandIn` comment at `seats.go:195` ("the one a hub with no tier gives") is about `gate_tiers`, not the measuring call, so it is still correct.
- F2: `noTierDescription` has no remaining reference in any `.go` file.

Tool calls:
1. One grep for both searches. My context lacked any repo-wide listing of these identifiers and phrases.

No throwaway repositories created.
