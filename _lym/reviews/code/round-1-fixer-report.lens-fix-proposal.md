```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1 and F2 (the two fixes carried out as proposed).

no findings

The new text matches the code on the points I checked:
- `internal/gatecli/green.go:330` skips ancestor entries without `RanOnTree` when `ranOnTreeOnly` is set. `:602` passes `g.exactTreeOnly` for that flag. That matches "only from a pass a run made on the ancestor's tree, never from an entry an earlier carry wrote".
- `:303` and `:537` apply `exactTree` on the call's own tree. That matches "on its own tree reuses only a pass of that tree, or of a tree formatting alone turned into it".
- The doc and field comments agree with the existing `greenRun.exactTreeOnly` comment at `:399-403`.
- `:671` sets `RanOnTree: true` only on entries a run wrote.

Tool calls:
1. `git grep` for `exactTreeOnly`, `RanOnTree` and `ranOnTreeOnly` in `internal/gatecli/green.go`. I read it to check that the new "never from an entry an earlier carry wrote" claim holds. My context held only the review's line-602 reference.
