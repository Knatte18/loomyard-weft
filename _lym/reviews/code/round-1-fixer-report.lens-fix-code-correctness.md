```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code (lens fix-code-correctness).

No BLOCKING or MEDIUM findings. One LOW:

- **LOW** — `FlagRiskProfileSettings` in `internal/gateslot/reinterpret.go` treats an explicit YAML null as a profile name.
  - A hub file holding `high_profile: null` or `high_profile: ~` is a scalar node whose `Value` is `"null"` or `"~"`.
  - The check `profile.Value == ""` does not skip it, so the function flags a profile named "null".
  - The config load decodes such a null into `""`, which keeps the run's own settings, so this flag is spurious.
  - Fix: also skip when `profile.Tag == "!!null"`.
  - This is rare, and the cost is one extra warning line.

Checked and correct:
- **`FlagRiskProfileSettings`**
  - `TrimPrefix("risk.high_profile", "risk.")` gives `high_profile`, the right key.
  - The returned file is always `existing`, and `rewrote` is nil.
  - The rows for an empty value, a missing key and a missing `risk` mapping all return nothing.
  - Registration is once-per-hub: `hubreconcile/reinterpret.go:56` and `:86` write a `ReinterpretedMarker` per ID, so a valid value that stays in the file is not flagged on every reconcile.
- **`ApplyCodeProfile`**
  - `module` can be nil, and indexing a nil map is safe.
  - A `code` area of `5` returns `loom.code: want a mapping, got 5`, and a nil `code` passes as before.
  - A held `review_parent_timeout_min` that lays below 1 is refused, and a block without the key keeps the layered value.
  - A null value for the key decodes without changing the layered value. That only errs in the test, where the layered value is 0, and never in production, where the layered value is at least 1.
- **`checkLaidCodeModels`**
  - A reviewer or fixer list that is empty or a single `""` is skipped, as `LoadConfig` does.
  - `["opus",""]` is refused at entry 2, and the assist, judge and seed keys still skip empty entries.
- **`codeKeyPath`** now returns `loom.code.<leaf>` through `FullKeyName`, and `areaCode` is not a plan area, so the module is `loom`. The gate run confirmed the messages.
- **Test rows**
  - The unknown key, bad model-spec, empty model entry, undefined fan, timeout below 1 and non-mapping rows each depend on the code they cover. The unknown-key row was seen failing with `KnownFields(false)`.
  - The empty-entry, timeout and non-mapping rows were not red-checked, but each would pass without its check, so each fails with the defect in place.
  - The fan row hard-codes the library's known-fan list, so it breaks whenever the shipped fan set changes. That is brittleness, not a defect.

Calls made:
1. `grep` on `internal/hubreconcile/reinterpret.go`, to confirm a flag-only reinterpretation runs once per ID through a marker. My context did not hold that file.

No throwaway repositories created.
