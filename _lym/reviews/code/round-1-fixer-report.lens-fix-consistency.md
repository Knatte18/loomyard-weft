```yaml
lens: fix-consistency
outcome: reported
```

no findings

Task: check the fix's change set for twins left stale. I looked for the old "listener fetches the wheels" attribution and the old tag wording.

- The wheel-fetching sentences now agree: `docs/gate-farm.md:197`, `docs/python-hub.md:193`, the two `internal/lymdirs/dirs.go` comments and `summary.md` all say the gate call fetches.
- The remaining "fetches … from the listener" lines are about the farm server binary, not wheels, so they were correctly left alone: `docs/gate-farm.md:68`, `docs/overview.md:1150`, `internal/gatecli/pair.go:93`, `internal/gatecli/farmssh.go:315` and `:399`.
- The tag rule agrees across the code doc comments (`internal/farmlisten/uvlock.go:394-395`, `:430`), `docs/python-hub.md:196` and `summary.md:36`. No other doc states the tag set.

Calls made:
1. One `grep` over `docs` and `internal` for listener, fetch, wheel, `cpNM` and stable-ABI wording. My context did not cover the sibling docs and comments, which the fix did not read.

No throwaway repositories created.
