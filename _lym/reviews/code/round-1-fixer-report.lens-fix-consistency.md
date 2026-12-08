```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix commit against its siblings and twins.

1. **MEDIUM**: `pattern/PATTERN-gate-slot.md` (~lines 144-146), the twin of the Finalize narrowing rule, was left as it was.
   It says neither flag is added for a beam's landing, nor when the diff touches a file `gateslot.Config.NarrowingTrusted` does not trust.
   The fix adds a third condition, a `gate.risk.high_paths` path (`internal/loomcli/roundgate.go:72`), and wrote it into `landingshed/doc.go`, `finalize.go` and `deps.go`, but not here.

2. **LOW**: `docs/overview.md:1216-1219` lists what `gate.risk` does: high widens scope-`own` keys, low narrows scope-`diff` keys, and each level may name a profile.
   It omits the effects this change set states in `template.yaml`: a high-risk change keeps `diff_only` tiers whole and stops Finalize narrowing, and a low-risk change narrows every tier on `finalize`.

3. **MEDIUM**: `internal/gateslot/template.yaml:18` and the third Design decisions bullet of `_lym/landing/summary.md` say a share that selects no test runs the tier "not at all, bar the shared_build build". This does not hold under the `go` scoper.
   The Go branch of `narrowDiffOnlyTiers` takes `scopeShare(result.Share)`, which never sets `noTests` (`scope.go` `scopeShare`).
   `buildOnly` is `tier.SharedBuild && share.noTests && len(invocations) == 0` (`tiers.go:192`), so an empty Go share runs no build.
   The template sentence covers every scoper, Go packages included.

No throwaway repositories created.

Tool calls:
- grep for risk, `diff_only` and trusted-narrowing mentions across the tree: the twins outside the edited files were not in context.
- `sed` of `PATTERN-gate-slot.md`, `overview.md`, `gateslot/doc.go` and `darnwiring.go`: those spans were not in context. `darnwiring.go` shares the lookup for a darn Finalize, which is consistent.
- grep for the lookup's consumers and for pattern and doc mentions: to confirm no other consumer of the changed lookup.
