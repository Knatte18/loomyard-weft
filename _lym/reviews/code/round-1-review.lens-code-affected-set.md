```yaml
lens: code-affected-set
outcome: reported
```

Lens `code-affected-set`: for each change the diff makes, find everything that reads, calls or asserts it, plus the repo rules that describe it.

**List: per change, the set found, covered or not**

1. **New lens `fix-code-consistency`** (`internal/lenses/template.yaml:371-381`). Covered.
   - Readers: `ResolveFan` through the `fix-code` fan, and the test's defined-lens cross-reference check (`internal/lenses/config_test.go:367-373`), which the new lens passes.
   - Lens count: the pin moves to 39 (`config_test.go:359`), and there are now 39 lenses.
   - Phrase pins: added at `config_test.go:443-448`.
   - No lens-set overlay (`internal/lenses/sets/*.yaml`) names any `fix-*` lens.
   - No other test or doc names the lens.
2. **`fix-code` fan reduced to three lenses** (`template.yaml:448-451`). Covered.
   - Assertions: the fan size (`config_test.go:374`) and the fan order (`config_test.go:393`) both match.
   - Config readers: `loom.code.fixer_fan` (`internal/loomengine/template.yaml:21`) and the darn `review_fix_fan` / hardenshed settings name only the fan, never its lenses, so they need no change.
   - Doc: `docs/overview.md:1967` names the fan and not its lenses, so it stays correct.
   - The hub's base file `_bolt/_lym/config/lenses.yaml` has `fans: {}`, so no hub-tuned copy keeps the old four-lens fan.
   - The fan stays under `MaxFanLenses`.
3. **`fix-consistency` and `fix-affected-set` left unchanged in `fix-plan` and `fix-discussion`** (`template.yaml:433-442`). Covered. The order pins at `config_test.go:390-391` are unchanged, and `writerFanGaps` only pairs the review fans with the twill fans, so the cut does not affect it.
4. **Study preamble `status: acted-on` with a new `outcome`** (`docs/research/lens-fan-overlap.md:7-11`). Covered.
   - The README index entry at line 86 is updated in the same change.
   - For an acted-on study, `PATTERN-research-preamble` requires the outcome to open without a status word. "the `fix-code` fan was cut…" meets that.
   - The rest of the report is left as it was, as the pattern requires.
5. **Commit message** (`60e846948`). Covered. It has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed: no check was loosened and no bug was fixed. "One fork in four" holds, since the fan goes from 4 to 3.
6. **Declared PATTERN changes**: the directive declares none, so there is nothing to land.

**Findings**

None. Every member of every affected set is covered.

Throwaway repositories created: none.

**Tool calls**

1. `ls internal/lenses/sets` plus a grep of docs and stencils for `fix-code` and `fixer_fan`: the manifest had not covered the lens-set overlays or `docs/overview.md`.
2. `sed docs/overview.md:1958-1975`, a grep of overview lens names and a find for the hub's `lenses.yaml`: to check whether the overview lists the fan's lenses and whether a hub-tuned copy overrides the fan.
3. A grep of the hub's `_bolt/_lym/config/lenses.yaml` for fan and lens overrides: the hub base file was not in context.
4. A grep of `internal` and `cmd` for other tests asserting the lens count or `fix-code` lens names: the manifest's grep had excluded nothing in Go, but it had not looked for count assertions.
