```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each branch the diff changes and every caller of `scalarSetTag`, running one concrete case through each step by step.

**Per function and branch: the case run and the verdict**

- **`scalarSetTag`, spelled-null branch** (`~`/`null`/`Null`/`NULL`): unchanged, and it returns `!!null`. Correct.
- **`scalarSetTag`, empty-value branch** (`value == ""`): runs before the new decode check and still keeps the leaf tag. On a `!!bool` leaf it writes `!!bool ""`, which no decoder takes, so the write check refuses it. This predates the diff and is correct as far as the diff goes.
- **Decode branch, `!!bool` leaf**:
  - `true` decodes, so the tag is kept. Correct.
  - `unattended` does not decode. The fallback resolves it to `!!str`, and the encoder writes it plain as `autonomy: unattended`. That is correct and is the case the task asks for.
- **Decode branch, `!!bool` leaf, `yes` / `on` / `off` / `y` / `n`**:
  - Before the diff, `!!bool yes` did not decode, so the write was refused.
  - Now the fallback writes it as the string `yes`. yaml.v3 then decodes that string into a typed Go `bool` as true (or false for `off`/`no`/`n`). See finding F2.
- **Decode branch, `!!int` leaf, `abc`**: written as the string `abc`, which a typed `int` loader refuses. Correct, and it matches the summary.
- **Decode branch, `!!int` leaf, `1.5`, `-0.5` and `1e3`**:
  - The `!!int` decode fails, so the fallback writes them under `!!float` as `max_runs: 1.5`.
  - yaml.v3 decodes a float64 into an `int` field as `int64(resolved)`, which truncates. `1.5` becomes 1, `-0.5` becomes 0 (and so passes the negative check), and `1e3` becomes 1000.
  - Before the diff, `!!int 1.5` did not decode and the write was refused. The diff now lets it through and the value is silently misread. See finding F1.
- **Decode branch, `!!float` leaf, `3`**: the `!!float` decode turns the int into a float, so the tag is kept and `!!float 3` is written and loads. This predates the diff. Correct.
- **Decode branch, `!!str` leaf, `81` / `true`**: `!!str` always decodes, so the tag is kept and the value is quoted. Correct.
- **Fallback, text that parses to no node** (`# c`, `"  "`): `Content` is empty, so the tag is `!!str` and the value is written quoted as text. Correct.
- **Fallback, mapping or sequence text** (`a: b`, `[a, b]`): the kind is not scalar, so the tag is `!!str` and the value is written quoted. Correct.
- **Fallback, alias or text that does not parse** (`*a`, `[a`): `Unmarshal` fails, so the tag is `!!str` and the value is quoted. Correct.
- **Fallback, scalar whose parsed text differs from the raw text** (`&amp;a true`, ` true`, `true # c`, `!!int 5`, `"true"`):
  - The parsed node's tag is paired with the raw text. For example `&amp;a true` on a bool leaf is written `!!bool '&amp;a true'`, which does not load, so the write check refuses it.
  - The old code kept the leaf's `!!bool` tag and was refused the same way. `"true"` comes back as the string `"true"`, quotes included, and the validator refuses it.
  - No outcome changes. Correct, with only a misleading loader message.
- **`decodesUnderTag`**: it decodes a hand-built node into `any`, and that matches a typed loader everywhere except two places. A float written to an int field truncates (F1), and the `yes`/`on` family is taken by a typed `bool` (F2). Both differences sit in the fallback that follows a failed check, not in the check itself.
- **`SetValues`, standalone path** (no board): the leaf tag comes from the existing file through `applyExistingOverrides` (`reconcile.go:399`). I ran an existing `autonomy: unattended` (stored as `!!str`) followed by `--set autonomy=true`:
  - The `!!str` tag decodes `true`, so it is kept, and the encoder quotes the value as `autonomy: "true"`.
  - `checkTaskSetting` gets the string `"true"` and refuses it, so the write is rolled back.
  - The key cannot be set back to `true` or `false`. See finding F3.
- **`SetSparse`, hub path**: the leaf tag always comes from the template, so `unattended` and then `true` both land as intended. Correct.
- **`setPerNameEntryLeaf`, with a typed template entry leaf**: same rule as `SetSparse`, so F1 and F2 apply to it as well.
- **`setShapedValue` and `setEntryValue`**: they pass `!!null`, and that path is unchanged. Correct.

**Findings**

- **F1 — BLOCKING, design, `internal/yamlengine/set.go:305-312`.** A fractional or exponent number set on an int key now lands and is silently truncated, where before it was refused. Example: `lym config beam --set max_runs=1.5` writes `max_runs: 1.5`, and `LoadConfig` reads it as 1. `-0.5` reads as 0 and passes the negative check. This contradicts the summary's claim "a value no key takes is still refused". Evidence:
  - the fallback picks `!!float`: `set.go:308-312`;
  - yaml.v3 truncates a float decoded into an int field: `gopkg.in/yaml.v3@v3.0.1/decode.go:641-645`;
  - the struct field is `MaxRuns int`: `internal/dobbyengine/config.go:102`;
  - the template value is the int `max_runs: 3`: `internal/dobbyengine/template.yaml:1`.
- **F2 — LOW, design, `internal/yamlengine/set.go:305-312`.** `yes`/`no`/`on`/`off`/`y`/`n` on a bool key used to be refused under `!!bool`. They are now written as text, and a typed `bool` loader takes them as true or false, so the write lands under YAML 1.1 meaning. That also contradicts "a value no key takes is still refused". Evidence:
  - `resolve` has no entry for `yes`, so `!!bool yes` failed before: `gopkg.in/yaml.v3@v3.0.1/resolve.go:159-170`;
  - the string-to-bool fallback in the decoder: `decode.go:677-689`.
- **F3 — MEDIUM, design, `internal/yamlengine/set.go:276-280` with `internal/yamlengine/reconcile.go:399`.** On the standalone `SetValues` path, a text value written over a bool template leaf leaves `!!str` as the file's tag. A later `--set autonomy=true` (or `false`) keeps that tag, is written `"true"`, and is refused by `checkTaskSetting`. The way forward the refusal names (`--set autonomy=&lt;false|true|unattended&gt;`) loops back to the same refusal. Evidence:
  - the existing file's tag overrides the template's: `reconcile.go:399`;
  - the encoder quotes a `!!str` holding `true`: `encode.go:446-454`;
  - `checkTaskSetting` takes only a bool or `unattended`: `internal/dobbyengine/config.go:224-231`.

**Tool calls**

1. Read the yaml.v3 `encode.go` ScalarNode case, to see how a node's style is chosen when it is marshalled. The context lacked the encoder.
2. Read `encode.go` lines 420-470, to see when the tag is dropped and when quoting is forced. The context lacked it.
3. Read the int, float and bool cases of `decode.go`, to see how a resolved value decodes into a typed field. The context showed only the start of `scalar`.
4. Read `template.yaml` lines 1-12 and the int fields of the beam `Config` struct, to confirm the leaf tags and Go types behind F1. The context lacked both.
