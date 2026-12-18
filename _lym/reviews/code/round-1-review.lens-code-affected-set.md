```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, I listed what reads, asserts or describes it.

**Affected set per change**

1. **`template.yaml`: `code-burler-fix` gains `lints: [comments]`.**
   - Readers: `gatecli/run.go:105,315` via `cfg.Gates[...].Lints` into `runKeyLints`, and `gateslot/tiers.go` `Gate`. Covered: both read the merged value, and `yamlengine/fill.go` `fillMapping` fills a missing `lints` into a hub entry because `gates` is not an open map.
   - Asserts: `gateslot/config_test.go` `templateDefaults`, covered by the diff.
   - The stderr line in `failurereport.go:218` ("lints no comments") stops printing for this key. Its one test, `scopes_integration_test.go:668`, uses `pr-review`, so it is unaffected.
   - `failurereport.go:220` prints "read no file" on hubs without Go extras. The summary names this.
   - Docs `docs/{rust,dotnet,typescript,python}-hub.md` list `code-burler-fix: {tiers: [0], scope: own}`. The `card` key is already shown there without its template lints, so these docs follow the existing pattern and are not made wrong.
   - The template comment at l.44 describes lints in general and stays correct.
   - `envkit.go:378` and `loomrecipe` testdata l.584 only name the key, so they are covered.
   - Stencils under `_bolt/_lym/stencils`: no fixer stencil says this gate lints no comments. Covered.
2. **`BurlerFixCommentsLintReinterpretationID` / `AddCommentsLintToBurlerFix`, registered in `configreg`.**
   - Readers: `hubreconcile/reinterpret.go` `applyReinterpretations` and `MarkReinterpretationsOnFirstWrite`, through `configreg.Modules()`.
   - Asserts: `configreg_test.go` ID order, covered.
   - The rewrote-line output is mailed to the orch, prefixed `gate.yaml `. **Not covered**: it names the key bare (finding 1).
3. **`encodeGateDocument` extraction.** Its callers, `RetireHardenLiveCopies` and `MoveWriterKeysToOwnScope`, keep the same output and errors. Covered.
4. **`doc.go`, the `reinterpret.go` file header and the `reinterpret_test.go` header.** They describe the new key value and change, and are consistent with the code. Covered.
5. **PATTERN declared changes:** none are declared, so there is nothing to land.
6. **Commit message:** there is no `Pattern-Departure:` trailer. A Root-Cause trailer is present and judged by other lenses.

**Findings**

1. BLOCKING · consistency · `internal/gateslot/reinterpret.go:177-179`
   - Summary: the new reconcile notice names the config key bare, as `gates.code-burler-fix.lints`. `PATTERN-config-key-names` requires the full `gate.gates.code-burler-fix.lints`, rendered through the package's `keyName` wrapper of `configengine.KeyName`.
   - Evidence: `PATTERN.md:25` holds the rule. `gateslot/keynames.go:92` holds `keyName`. `hubreconcile/reinterpret.go` only prefixes `gate.yaml `, which is a file name, not the module key prefix.
   - Why the test misses it: the enforcement scan in `configreg/keynames_enforcement_test.go` indexes a per-name map as one key, not its entries, so it cannot catch a `gates.%s` literal. No mechanical gate decides this.
   - Precedent: the sibling at `reinterpret.go:121` makes the same slip, but the rule outranks that.
   - Fix: build the path with `keyName(GatesKey + "." + burlerFixGateKey + ".lints")` and update the `addedLine` literal in `reinterpret_test.go:165`.

**Tool calls**

1. Grepped `PATTERN.md` for the key-names entry, the `keyName` helper, the `gates.` literals in `reinterpret.go`, the reinterpretation tests and the hub docs. My context lacked the key-name rule's text, the helper's location and the docs' gate blocks.
2. Searched for the key-names enforcement test file. I needed to know whether a mechanical test already decides finding 1.
3. Read the enforcement test's comments. They show what the scan indexes, which tells whether it catches per-name map entries.

I created no throwaway repositories.
