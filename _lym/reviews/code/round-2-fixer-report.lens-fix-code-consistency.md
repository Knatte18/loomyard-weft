```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change (the `septim-osrelease` entry in `sources.yaml`) agrees with its surroundings and covers its whole set.

Sets left unchecked: none. F1 is the only finding, and I searched all of its sites.

no findings

- `_lym/landing/summary.md:36` still agrees: it says the file is rebuilt, not recorded, and that `sources.yaml` marks it that way.
- `lymnet/testkit/farmkit/probes.go:17` and `:70` still agree: the file name and its bytes are unchanged.

Tool calls (1 of 6): one grep for "recording", "recorded", "rebuilt" and "osrelease" over `probes.go`, the `farmserve` and `peerservice` tests, `docs/gate-farm.md` and `_lym/landing/summary.md`. My context did not show which other text describes this recording's source.

I created no throwaway repositories.
