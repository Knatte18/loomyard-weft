```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: everything the diff's changes reach outside the lines they touch.

**Per change, the set found and whether it is covered**

1. **What `parseSetFlags` returns** (`""` and `''` now become the empty string)
   - Caller: `dispatch`, at `internal/configcli/configcli.go:547`. It is the only caller, and it hands the pairs to `setPairs` and then `configengine.Set`. Covered.
   - Every other place that builds a KV for `configengine.Set` writes its values from code, not from the flag: `hubreconcile/accountletters.go:98`, `dobbyengine/hubdefaults.go:141`, `dobbyengine/reinterpret.go:224,409,422,654`, `gatecli/pair.go:380` and `hardencli/cli.go:292`. None of them should pick up the new reading. Not affected.
   - `writtenKeys` at `configcli.go:914-924` reads the raw flags but only cuts out the key, so the value change does not reach it. Not affected.
   - The setters downstream are `yamlengine` `setShapedValue` (`set.go:537-549`), `scalarSetTag` (`set.go:324-330`) and `stringNode`. They already handle `""` the way they handle `key=`, so nothing there has to change. Covered.
   - Refusals that echo `pair.Value` back (`configengine/set.go:73,77`, the moved-key refusals) now show `key=` where they used to show `key=""`. That is the same suggestion in a different spelling, and nothing asserts on it. Covered.
   - Test: the two new rows of `TestDispatchSetProfiles` (`configcli_test.go:1468-1477`). No other test in the package sets `=""` or `=''`. Covered.
2. **`lym config` long help** (`buildConfigLong`, `configcli.go:621`)
   - Readers: the cobra help output. No test asserts this text, and none should, since it is prose for people. Covered.
3. **`configcli` package doc** (`doc.go:54`)
   - It names no tooling, cites the PATTERN entries it should, and follows the repository's conventions. Covered.
4. **User docs**
   - `docs/overview.md:565-577` lists the value spellings `--set` takes (open-map entries, flow lists, refusals). It says nothing about empty values. The diff leaves that text accurate but does not add the new spelling. LOW finding below.
   - `docs/gate-farm.md` only gives examples and is not affected.
   - No stencil or spec describes `--set` value spellings. Not affected.
5. **Repository rules, PATTERN entries and commit messages**
   - No PATTERN changes are declared. `PATTERN-config-key-names` does not apply, because the help text's `key=` is a placeholder, not a config key name.
   - Commit `9eb758d18` carries a `Root-Cause:` trailer that names the defect the diff removes (the value of two quote characters passed through as text).
   - Commit `c905d45ef` claims a doc rewording. The diff's `doc.go` line uses backticks for `key=`, which bears that claim out.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed, and none is present. Covered.

**Findings**

- **LOW** · consistency · `docs/overview.md:565-577`
  - Summary: the user doc's paragraph on `--set` value spellings does not say that `key=`, `key=""` and `key=''` each set the empty string. The help text and the package doc now say so, and this paragraph lags them.
  - Fix: add one sentence after line 572, or leave it out if the help text is judged enough.
  - Evidence: `docs/overview.md:565-577` and `internal/configcli/configcli.go:621`.

**Tool calls**

1. `grep` across docs, specs and stencils for empty `--set` values. Context lacked any search of docs and stencils. The output was too broad.
2. `grep`, narrowed to user docs, stencils and specs naming `lym config ... --set`. Same reason.
3. `grep` of the `--set` lines in `docs/overview.md` and `docs/gate-farm.md`, to read the two docs the narrowed search found.
4. `Read` of `docs/overview.md:563-578`, to read the paragraph on `--set` value spellings whole.

I created no throwaway repository.
