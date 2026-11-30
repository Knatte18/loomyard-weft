---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: LOW
    class: consistency
    location: internal/yamlengine/set.go#scalarSetTag
    summary: "YAML 1.1 boolean spellings (y, yes, on, off, n, no and their case variants) set on a !!bool leaf are still written as plain text, and yaml.v3 decodes that text into a typed Go bool as true or false, so they land where the explicit !!bool tag used to refuse them. The change description at _lym/landing/summary.md, under Design decisions, still claims that a value no key takes is still refused, and it never names this change. The code took neither choice the prior finding offered."
    fix: "Take the accept choice, since beam.autonomy itself refuses these spellings through checkTaskSetting in internal/dobbyengine/config.go and a typed bool loader reads them with their YAML 1.1 meaning. Leave internal/yamlengine/set.go as it is. In _lym/landing/summary.md, under ## Design decisions, replace the clause `and a value no key takes is still refused: an integer key set to `abc` is now written as the string `abc`, which the module's loader refuses as before, with a plain unmarshal error in place of the tag error.` with: `A value a key's loader cannot decode is still refused: an integer key set to `abc` is now written as the string `abc`, which the module's loader refuses with a plain unmarshal error in place of the tag error. A YAML 1.1 boolean spelling such as `yes` or `off` on a boolean key is now written as text and lands, since a Go bool decodes it as true or false; `beam.autonomy` refuses it, since its check takes only `false`, `true` or `unattended`.` Then run `lym loom validate-description` on the file."
prior:
  - id: F1
    status: resolved
    answer: "scalarSetTag now keeps leafTag when the value resolves to a scalar type other than !!str, so `max_runs=1.5` keeps !!int and the write check refuses it. yaml.v3 would otherwise truncate the float into an int field (decode.go, reflect.Int case float64). TestDispatchSet's `a fraction set on an integer key is refused` row pins this through the beam loader, and TestSetSparse's `port=abc` row pins the text case."
  - id: F2
    status: resolved
    answer: "After autonomy=unattended the file holds !!str. A later --set autonomy=true takes the pristine template's !!bool tag, has its style reset, and is written `autonomy: true`, which checkTaskSetting accepts as a bool. The fixer's narrower rule, retagging only a text leaf, is sound: it keeps a fraction the file holds on batcher's integer-spelled *float64 budget key. TestSetValues' `a boolean set over text` row pins the set-back."
  - id: F3
    status: resolved
    answer: "TestSetValues' `text set over a boolean leaf is written as text` row drives the !!bool to !!str branch. The `a boolean set over text` and `a number set over text under a name the template lacks` rows drive the !!str to typed branch."
  - id: F4
    status: open
    answer: Carried as F1 with class consistency, since the parent ruled it in scope.
  - id: F5
    status: resolved
    answer: "The per-name sentences in set.go's SetValues doc, layers.go's SetSparse doc and doc.go now say the key is written under the tag a set over the entry's leaf takes, or as a flow list."
---

### [LOW] YAML 1.1 boolean spellings now land on a boolean key, which the change description does not say

**Location:** `internal/yamlengine/set.go#scalarSetTag`; the text to change is in `_lym/landing/summary.md`, under `## Design decisions`.

**Issue:** `scalarSetTag("!!bool", "yes")` fails `decodesUnderTag`, since yaml.v3's `resolve` refuses `!!str yes` as a `!!bool`.
The value's own text resolves to `!!str`, so the leaf is written as plain `yes`.
A Go bool field decodes plain `yes`, `on` and the other YAML 1.1 spellings (yaml.v3 `decode.go`, the `reflect.Bool` case) as true or false.
Before the change the explicit `!!bool yes` made every decode fail, so the write was refused.
On `beam.autonomy`, `LoadConfig` reads the key into `map[string]any`, and `checkTaskSetting` refuses `"yes"`, so the beam key behaves well.
On any other typed boolean key the spelling now lands.
The description's claim that a value no key takes is still refused does not mention this, and the parent ruled the finding in scope.

## Focus verdicts

- `scalarSetTag` against every leaf tag and value kind:
  - `!!int`: a fraction, exponent (`1e3` resolves to `!!float`) or negative fraction keeps `!!int`, and the load refuses it.
    Text is written as `!!str`, and the int loader refuses it.
  - `!!float`: an integer or a fraction decodes under the tag and lands.
    Text is refused by the float loader.
  - `!!bool`: `true` or `false` lands; `5` or `1.5` keeps `!!bool` and is refused.
    Text such as `unattended` is written as text, which `dobbyengine.LoadConfig` takes for `beam.autonomy`.
    YAML 1.1 spellings are written as text, as F1 above records.
  - `!!str`: every scalar decodes and keeps `!!str`, so `81` stays a string.
  - `!!null`: the value takes its own resolved tag.
  - The description's claim matches this, except for the YAML 1.1 spellings.
- Set-back sequence: on the `SetValues` path a text leaf takes the template's tag again, so `autonomy=true` or `false` lands as a boolean after `unattended`, and `checkTaskSetting` accepts it.
  `SetSparse` always takes the template's tag, so the hub path was never affected.
  For integer and float keys, text never lands, since their typed loaders refuse it, so the sequence cannot arise from a set.
  Per-name entry leaves under a name the template lacks fall back to the entry leaf through `splitPerNameEntryKey`.
  The row `a number set over text under a name the template lacks` covers them.
  A new name goes through `setPerNameEntryLeaf`, which builds a fresh node from the entry leaf's tag and ignores what the file held.
- Test rows: the three new `TestSetValues` rows named under F3 drive the tag-change branch.
  None of them holds a quoted value in the file, so the style reset is not pinned.
  That reset predates the diff, and a missing reset would emit an explicit tag that still decodes, so it is no finding.
  `TestDispatchSet`'s `max_runs=1.5` row pins the write-path refusal of a mistyped value.
  It discriminates, since without the kept tag yaml.v3 would truncate 1.5 to 1 and the write would land.
- Doc sentences: `SetValues`', `SetSparse`', `scalarSetTag`'s and `doc.go`'s sentences match the code, the per-name `P.<name>.<rest>` ones included.
  The `SetValues` sentence that the set keeps the existing tag except on text holds for the per-name leaf branch too.
