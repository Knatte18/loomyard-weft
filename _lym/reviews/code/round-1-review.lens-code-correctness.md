```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes through concrete inputs.

**Cases run**

- `partCount` (`internal/raddleparser/check.go:696-703`):
  - 3 parts, no reason: nil. Correct, since the bound is inclusive.
  - 4 parts, empty `PartsReason`: one `parts-over-bound`. Correct.
  - 4 parts, `PartsReason` of spaces only: trimmed to empty, so a finding. Correct.
  - 4 parts with a reason: nil. Correct.
  - 4 parts, `Filing` true: nil. Correct.
  - 0 parts: nil. Correct; coverage and shape own that case.
  - The detail text renders "each part past the 3 cannot merge". The wording is wrong, but the logic is correct.
- `costLines`, empty or whitespace-only `cost.line`: the trim makes it `""`, so only `cost-missing` fires and `cost-runs` does not. Correct: one finding.
- `costLines`, 2 parts, `"2 runs of two arras parts"`: matches `2`, passes. Correct.
- `costLines`, 1 part, `"1 run of one arras part; its cell reads too few runs"`: matches `1`; "too few runs" has no digit. Passes, correct.
- `costLines`, 3 parts, `"1 run"`: `1` ≠ `3`, so `cost-runs`. Correct.
- `costLines`, digit inside a token:
  - 2 parts, `"12 runs"`: there is no `\b` between `1` and `2`, so no `2` match, and `cost-runs` fires. Correct.
  - `"v2 runs"`: no match. Correct.
  - `"2 running"`: `run` followed by `n` has no `\b`, so no match. Correct.
  - `"rune"`: no match. Correct.
- `costLines`, 3 parts, `"5 runs of five parts; the arras cell rests on 3 runs"`: `FindAllStringSubmatch` plus `ContainsFunc` accepts any match equal to 3, so it passes though the line's own run count is 5. **Wrong result**, see finding 1.
- `costLines`, `"02 runs"` for 2 parts: `"02"` ≠ `"2"` as strings, so `cost-runs` fires. Harmless false refusal; agent-written lines use plain digits.
- `costLines`, `Filing` true with a misstated count: `cost-runs` is skipped and `cost-missing` still runs. Correct.
- `costLines` reads only `cost.line`; a run count in `next_best.line` is not taken. Correct.
- `PartsReason` JSON round trip with `omitempty`: an empty reason writes no key, so files the new code writes without a reason stay readable by the old parser. Correct.
- Approve path (`raddleverbs.go:192`, `CheckRaddleProposal(..., false)`): a proposal written before this change and not yet approved, `cost.line` `"two tapestry parts"`, now fails `cost-runs`. The refusal names `lym loom raddle-propose` as the way forward, and the run sits at Raddle-Write, where the agent can revise. A behaviour change, not a defect.
- Filing path (`raddlewiring.go:194` with `true`; `raddlefile.go:446` re-check with `Filing: true`): both new checks are skipped, so an older approved proposal still files. The summary's claim holds for every path that runs `Check` with `Filing` true.

**Findings**

1. **LOW · design** · `internal/raddleparser/check.go:715` (`costLines`, `statesRuns`)
   `cost-runs` passes when any `&lt;N&gt; runs` figure in `cost.line` equals the part count, even when the line's own stated run count differs.
   Example: 3 parts and the line `"5 runs …; the cell rests on 3 runs"`. A cost cell's sample count, the "too few runs" vocabulary the spec uses for the cost cells, can satisfy the check.
   Evidence: `runCountPattern` at `check.go:72`, the `ContainsFunc` over every match at `check.go:715`, and the spec's `cost.line` text "states the run count … as `&lt;N&gt; runs`" at `contracts/specs/raddle-proposal-spec.md:70`.
   `partSizes` uses the same any-match semantics for `changed lines`, so the two are consistent. The consequence is limited to a misstated cost line that escapes the check.

2. **NIT · consistency** · `internal/raddleparser/check.go:702` (`partCount` detail)
   The way-forward text renders "why each part past the 3 cannot merge into another". It should read "past the third", as the spec and stencil word it.
   Evidence: the `fmt.Sprintf` at `check.go:702`, and `contracts/stencils/raddle/raddle-template-agent.md:69` "each part past the third".

Tool calls: none. My inherited context held every definition and caller this lens needed. No throwaway repository was created.
