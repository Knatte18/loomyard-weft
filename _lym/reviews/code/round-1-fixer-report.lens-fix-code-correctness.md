```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (fix-code-correctness lens).

**MEDIUM: Finalize's `--diff` call still runs a `diff_only` tier whole when its share selects no test**
- **Changed text:** the empty-share loop in `narrowTiersByDir` (`internal/gatecli/scope.go`), the `diff_only` sentence in `internal/gateslot/template.yaml:18`, and the "runs not at all" lines in `internal/gatecli/doc.go` and `_lym/landing/summary.md`.
- **Trace:** a dotnet hub, `finalize` listing a `diff_only` tier1 without `shared_build`, a change to `Unused.cs` only, and a merge-in that brought no parent commits on a tree another verify passed.
  `gateAndFix` sets `overDiff`, so the call carries `--diff`.
  `withGateScope` then sets `all = false`, and `computeScope` takes the computed form, never `narrowDiffOnlyTiers`.
  `assignShare` hands tier1 the `noTests` share, and `scopeInvocations` returns `runsWhole`.
- **Result:** the slow tier runs whole on this landing path, for exactly the change F1 describes.
  The F1 test drives only the call without `--diff`, so it does not catch this.
- **Bound:** the review's `fix` said to leave the computed form on its current rule.
  However, `template.yaml:18` says that a key of scope `all` runs a `diff_only` tier not at all when the share is empty, which is false for the `--diff` call.
  Either the code covers `--diff` on a scope-`all` key, or the texts state the exception.

No other findings. These traces hold:
- **Empty share:** a `carry: false` tier narrowed by low risk still runs whole through `tier.NoCarry`. A fallback share has no `noTests` and stays whole.
- **High-risk lookup:** a config load error still returns `(false, err)`, and `changeTrustsNarrowing` then runs the call as it is.
- **Low-risk gating:** on keys other than `finalize`, `DiffOnlyTiers` returns the `diff_only` tiers with no line, as before.
- **Reinterpretation:** an absent, unknown or `none` scoper flags nothing. `go` flags the risk keys and no tier.
- **Tests:** each new assertion failed in the parent's red-check run with its code broken.

I made no further tool calls and created no throwaway repository.
