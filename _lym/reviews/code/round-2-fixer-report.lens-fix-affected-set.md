```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F1's fix covers every place that describes how much write access the creel directory gets.

My list (findings I left unchecked): none.

No findings.

- F1's set is every description of how wide the write rule on the hub's creel socket directory is. Only `_lym/landing/summary.md` stated that width, and its bullet now says what the area may make there.
- `internal/areaengine/ruleset.go:69` says why the rule exists ("makes its socket in the directory and removes a stale one"). It does not claim how wide the rule is, and the review says to leave `ruleset.go` as it is.
- `internal/areacli/area_test.go:868` already says the area writes files there.
- `internal/areaengine/doc.go:65`, `docs/area-contract.md` and `docs/overview.md` mention the creel directory but say nothing about its write access.

Throwaway repositories created: none.

Tool calls:
- A grep of the repository's `.md` and `.go` files for "little wider", "make-socket" and "creel director…". My context held only `summary.md` and `ruleset.go`, not the other files that might describe the rule.
- A read of `internal/areaengine/doc.go:55-75` and a grep for "creel" in `docs/area-contract.md`, `pattern/PATTERN-closed-area.md` and `docs/overview.md`, to check whether those docs say how wide the rule is. My context did not hold them.
