```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I walked each function and branch the diff adds or changes through concrete inputs.

**Per function or branch: the case run, and whether it is correct**

- **`Config.MeasureCall` (`internal/gateslot/tiers.go:537`), hub with no tier, key `darn-write` of scope diff.** `Gate` reaches its `len(c.Tiers) == 0` branch (tiers.go, the `Gate` body) and returns `GateKey{Scope, Lints}, nil`. `MeasureCall` then returns `"", nil` from its new early return. Correct.
- **`MeasureCall`, hub with no tier, key absent (`nope`).** `Gate` refuses first with "gates holds no key", before the new early return. Correct: an undeclared key still fails, as the `config_test.go` "a key the config does not hold is refused" row shows.
- **`MeasureCall`, hub with no tier, key with an empty tier list.** `Gate` refuses with "gates.&lt;key&gt; is empty" before the tier check. Correct.
- **`MeasureCall`, hub with no tier, key of scope card.** Returns `""` with no refusal, because the scope-card refusal now sits after the early return. Correct for its purpose: no call is named, so no unrunnable form reaches a prompt.
- **`MeasureCall`, hub with tiers but no tier0.** `Gate` calls `RequireTier0` and refuses. The early return is never reached because `len(c.Tiers) &gt; 0`. Correct; the `withoutTier0` row holds this.
- **`MeasureCall`, hub with tiers (target, `{args}`-less and covered cases).** The code path is unchanged from the base and the existing rows still pass (tier0 run: 720 passed, 0 failed). Correct.
- **`DarnTable` (`internal/darnengine/spec.go:113`), `GateFixed=true` with `MeasureCall=""`.** The required-fields loop no longer holds `MeasureCall`, so the table builds and `makeChangeList` gets `""`. Correct for the one production caller: `darnwiring.go:345` passes `""` only when `MeasureCall` returned `"", nil`, which now happens only on a hub with no tier. On a tiered hub `MeasureCall` either returns a non-empty call or an error, and `darnwiring` propagates the error (`darnwiring.go:346-348`). No case swallows an error.
- **`DarnTable`, `GateFixed=false` with `MeasureCall` set (the parity stand-in at `shuttleparity/seats.go:218`).** The ungated fragment holds no `measure_call` marker, and an unused value is harmless under `Fill`. Correct.
- **`makeChangeList` → `stencil.Fill`, gated fragment, `measure_call=""`.** `unfilledTopLevelMarkers` sees no top-level `measure_call`, since it now sits only inside the `if`. `presentButEmptyBranchMarkers` reaches the `IfNode`; `confidentlyTrue(.measure_call)` is false for `""`, so the branch is not walked and nothing is reported. Execution with `missingkey=error` has the key present, so no error, and the `{{- else}}` body renders. Correct.
- **`makeChangeList` → `stencil.Fill`, gated fragment, `measure_call="lym gate test --gate darn-write -- &lt;args&gt;"`.** `confidentlyTrue` is true, so the branch is walked; its `{{.measure_call}}` is non-empty, so nothing is reported. The `if` body renders with the call substituted. Correct.
- **Trim markers in the rendered text (`darn-fragment-make-change-gated.md:38-60`).**
  - `{{- if` trims the newline after line 38. The `if` body starts with `\n   Learn…`, so line 38 still ends with its own newline.
  - `{{- else}}` trims the newline after line 53, and the else body starts with `\n   This hub…`.
  - `{{- end}}` trims the newline after line 58 (or 53 in the taken branch). The text after `end` starts with `\n   The measurement calls…`.
  - Both renders therefore keep one item-3 block with three-space continuation indentation, with no blank line and no joined line. Correct.
- **`darnwiring.go` `wireDarn` closure, gated writer on a hub with no tier.** `LoadConfig` succeeds, `MeasureCall` gives `"", nil`, and `DarnTable` builds with the no-tier wording. Preflight's `CheckMarkers` checks the outer table's values, where `make_change` is non-empty. Correct.
- **`wireDarn`, `gateslot.LoadConfig` fails (absent gate.yaml).** The error is returned unchanged, so behaviour is the same as at the base. Correct.

**Findings**

None. Every changed function and branch gave the correct result for each case above, and no error path swallows or misreports a failure.

I made no tool calls and created no throwaway repository.
