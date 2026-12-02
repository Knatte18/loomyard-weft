```yaml
lens: fix-consistency
outcome: reported
```

Three findings.

1. **MEDIUM** — `_lym/landing/summary.md`, "Design decisions", the line "No message test per refusal is added: tests no longer cover every refusal corner one by one."
   - The fix added six refusal rows to `TestApplyCodeProfile`: unknown key, bad model-spec, empty reviewer entry, undefined fan, timeout below 1, non-mapping area. Each asserts an exact message.
   - The line now contradicts the change set. The review also found the line's rationale did not cover this diff's validation.
   - The summary also leaves out the new `FlagRiskProfileSettings` reinterpretation and the load-matching checks added for F4 and F9.
   - The "What changes" bullet says the laid values are checked "as the loom config load checks them", which is now true. It lists no `review_parent_timeout_min` check and no non-mapping refusal.

2. **LOW** — `docs/overview.md:1042`: "each level may name the run profile whose Code-Review budget the run takes."
   - This is the twin of the reworded `internal/loomcli/doc.go`, `internal/runprofile/doc.go` and `internal/gateslot/template.yaml` text. It still says "budget" when the run now takes every `loom.code` key.
   - It is outside the review's named locations, but it is the same stale premise as F6 and F8.

3. **LOW** — `internal/loomengine/codeprofile.go`, the doc of `ApplyCodeProfile`.
   - The doc lists the refusals as "an unknown key, a value of the wrong shape, a negative bounce count, a model-spec that does not parse, or a fan lenses.yaml under dirs does not define."
   - It omits two refusals the fix added: a `review_parent_timeout_min` below 1, and a `code` area that is no mapping. The second fits "wrong shape" loosely.
   - The doc of `checkLaidCodeFans` (the unmodified function) is consistent.

No other staleness found. These agree with the fix:
- the `OwnScopeReinterpretationID` registration order,
- `configreg_test.go`'s expected ID list,
- the `reinterpret.go` file header,
- the `keynames.go` comments, which already say "Code-Review settings".

Tool calls:
1. grep across `internal` and `docs` for other "budget", reinterpretation-ID and Code-Review-budget wording. My context lacked a repo-wide search for stale siblings.
