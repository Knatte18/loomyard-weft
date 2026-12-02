```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run**

- **`ApplyCodeProfile`, settings without a `loom` module** (`{"darn": {...}}`): `module` and `block` are nil, the loop runs zero times, both checks skip, and cfg comes back unchanged. Correct.
- **`ApplyCodeProfile`, `loom.code: 5`** (a scalar where the area mapping belongs): runprofile's `decodeProfile` guarantees only that each module value is a mapping, not the area under it. The `.(map[string]any)` assertion yields nil, so nothing is laid and no error comes back. The doc's "a value of the wrong shape" refusal does not hold here. **Finding F-C3.**
- **`ApplyCodeProfile`, error mid-loop:** it returns `Config{}` and the caller returns its original cfg, so no partial state leaks. Correct.
- **`layCodeKey` `max_bounces`:** `nil` clears the soft cap, `3` sets it, `-1` and `"3"` are refused. Correct; same rules as the removed code.
- **`layCodeKey` `hard_max_bounces`:** `nil` keeps cfg's value and `0` sets 0, as before. Correct.
- **`layCodeKey` `reviewer_fan: ["review-code", ""]`:** marshal, then a strict decode into the existing `*CodeConfig`. `FanList.UnmarshalYAML` replaces the slice and other fields stay. Correct.
- **`layCodeKey` unknown leaf `reviewr_fan`:** `KnownFields` makes the decode fail with "field reviewr_fan not found", prefixed `loom.code.reviewr_fan:`. Correct.
- **`layCodeKey` `reviewer_model: {a: b}`:** `ModelSpecShapeError`, prefixed with the path. Correct.
- **`layCodeKey` `review_parent_timeout_min: 0` (also `-5`):** it decodes and is laid, and no check follows. `LoadConfig` refuses a value below 1 (`internal/loomengine/config.go:1040`). The laid 0 reaches `review.go:104` as a zero-minute parent-review deadline. **Finding F-C1.**
- **`layCodeKey` `auto_accept: null`:** decodes to false, the same as the load. Correct.
- **`checkLaidCodeModels` `reviewer_model: ["opus", ""]`:** the empty entry is skipped and the list is accepted. `LoadConfig` runs `ValidateModelSpecList` on any list that is not `Unset()` (`config.go:911-917`), and `modelspec.Parse("")` refuses `""` (`internal/modelspec/parse.go:41`). The load would refuse the list; the lay accepts it. The same holds for `fixer_model`. **Finding F-C2.**
- **`checkLaidCodeModels` `reviewer_model: ""` and `[]`:** `Unset()` holds, and both paths accept. Correct.
- **`checkLaidCodeModels` assist, judge and seed with `""`:** skipped, matching `ValidateAssistModelList` and the load's judge/seed loop. Correct.
- **`checkLaidCodeModels` `judge: "bad spec"`:** `Parse` fails, giving "loom.code.judge entry 1: …". Behaviour is correct, but a scalar key is reported as "entry 1". Cosmetic, no finding.
- **`checkLaidCodeFans` `reviewer_fan: null`:** the laid list is nil, so it is refused as an empty list, matching `ValidateFanKeys`. Correct.
- **`checkLaidCodeFans` unknown fan `"nope"`:** lenses loads once and `ResolveFan` errors with the path and entry. Correct.
- **`checkLaidCodeFans` when `lenses.Load` fails:** the error is prefixed with the path. Correct.
- **`checkLaidCodeFans` with the key absent from the block:** skipped, so a bad layered value is not re-checked, since the load already checked it. Correct.
- **`withRiskBudget`, the `dirs` refactor:** same value as before, now reused. Correct.
- **`withRiskBudget`, first `ApplyCodeProfile` error:** returns the original cfg and the `invalid()` message `config key profiles.<n>.<r>.loom.code.<leaf>: …`. Correct.
- **`withRiskBudget`, second `ApplyCodeProfile` (over `Config{}`):** every check depends only on held block values, so it cannot fail where the first call passed. Its error branch is unreachable but harmless. Correct.
- **`withRiskBudget`, hard cap below soft after the lay:** refused with cfg unchanged. Correct.

**Findings**

- **F-C1 — MEDIUM, design.** Location: `internal/loomengine/codeprofile.go:55-82` (`layCodeKey` and `ApplyCodeProfile`).
  - Summary: a profile block's `loom.code.review_parent_timeout_min` of 0 or below is laid unchecked. The loom config load refuses it, so the lay accepts a value the load would refuse, and the run gets a zero or negative parent-review deadline.
  - Evidence: `internal/loomengine/config.go:1040-1041` refuses values below 1; `internal/loomengine/review.go:104` turns the value into the deadline; the `ApplyCodeProfile` doc (`codeprofile.go:28-30`) promises the load's refusals.
- **F-C2 — MEDIUM, design.** Location: `internal/loomengine/codeprofile.go:98-125` (`checkLaidCodeModels`).
  - Summary: it skips empty entries in `reviewer_model` and `fixer_model`, so a list such as `["opus", ""]` is accepted. The load refuses that list through `ValidateModelSpecList`, which takes no empty entry unless the whole list is unset.
  - Cause: the check copies the assist-list rule onto every model key instead of reusing the load's per-key validators.
  - Evidence: `internal/loomengine/config.go:911-917`; `internal/burlerengine/modelkeys.go:78-88`; `internal/modelspec/parse.go:41-42`.
- **F-C3 — LOW, design.** Location: `internal/loomengine/codeprofile.go:32-33`.
  - Summary: a `loom.code` value that is not a mapping, such as `code: 5` or `code: [a]`, is silently ignored rather than refused. The doc promises a wrong-shape value is an error, and the load would fail to unmarshal it.
  - Evidence: `internal/runprofile/runprofile.go` `decodeProfile` checks only module-level mappings; `codeprofile.go:33` drops the assertion's ok.

**Tool calls**

1. `sed internal/loomcli/riskbudget.go:60-110` and grep of runprofile: needed `withRiskBudget`'s full body after the diff and runprofile's decoding, which the manifest lacked.
2. `sed internal/runprofile/runprofile.go:140-260`: needed which shapes runprofile guarantees for a block's module values.
3. grep of `Code.ReviewerModel`, `Code.FixerModel` and `Code.ReviewParentTimeoutMin` consumers: needed where a laid timeout and model list reach at runtime.
4. grep of `loomSegmentModelSource`: needed how a segment model list is used at run start.

I created no throwaway repositories.
