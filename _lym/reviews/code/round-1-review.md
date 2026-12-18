---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/reinterpret.go#AddCommentsLintToBurlerFix
    summary: The reconcile notice names the config key bare as gates.code-burler-fix.lints, where PATTERN-config-key-names requires the full gate.gates.code-burler-fix.lints rendered through the key-name helper from named constants.
    fix: "In internal/gateslot/reinterpret.go, add a named constant for the lints leaf, such as `gateLintsLeaf = \"lints\"`, and use it in the `mappingValue(entry, ...)` call. Then build the notice's key with `keyName(GatesKey + \".\" + burlerFixGateKey + \".\" + gateLintsLeaf)`, the package's wrapper of configengine.KeyName at internal/gateslot/keynames.go:92, where the message now writes `gates.%s.lints`. Update the `addedLine` literal in TestAddCommentsLintToBurlerFix (internal/gateslot/reinterpret_test.go) to the full name the helper renders. That should be `gate.gates.code-burler-fix.lints`, but the exact output of configengine.KeyName for module `gate` is unverified, since I did not read its body."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/reinterpret.go#AddCommentsLintToBurlerFix
    summary: A code-burler-fix entry or lints list written as a YAML alias is skipped, which leaves a tuned list without comments. A lints list carrying an anchor that another key aliases is appended in place, so the aliasing key, such as darn-write, gains comments too.
    fix: "In AddCommentsLintToBurlerFix, before the append, check whether the entry node or the lints node has Kind yaml.AliasNode, or whether the lints node has a non-empty Anchor. In that case, return the existing bytes unchanged with one flagged line. The line names the full key (built as in F1) and says the operator adds comments to it with `lym config gate` from the prime. Add one row to TestAddCommentsLintToBurlerFix with an anchored list that another key aliases, asserting the file stays unchanged and the flagged line is returned."
  - id: F3
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/reinterpret.go#AddCommentsLintToBurlerFix
    summary: A present null lints value (lints with no value, or ~) decodes to no lints like lints [] does, but the rewrite leaves it without the comments lint, and the doc comment does not name that shape.
    fix: "In AddCommentsLintToBurlerFix, treat a lints node of Kind yaml.ScalarNode with Tag `!!null` like an empty sequence. Set it to Kind yaml.SequenceNode with Tag `!!seq`, Value empty and Content holding the comments scalar, then encode and report the same rewrote line. Add a `lints: ~` row to TestAddCommentsLintToBurlerFix next to AnEmptyListGainsComments."
---

### [BLOCKING] Reconcile notice names the gate key without its module

**Location:** `internal/gateslot/reinterpret.go#AddCommentsLintToBurlerFix`

**Issue:** The rewrote line says `added comments to gates.code-burler-fix.lints: ...`.
`PATTERN-config-key-names` requires a key named in a message to be named in full, `<module>.<dotted path>`, and requires Go to render it through `configengine`'s key-name helper from named constants.
The other gate reinterpretations in the same file already build their notices with `keyName(...)`, at `reinterpret.go:277`, `:308`, `:322`, `:349` and `:396`.
The `gate.yaml ` prefix that `hubreconcile` adds is a file name, not the module prefix.
The sibling `MoveWriterKeysToOwnScope` line at `reinterpret.go:121` has the same slip, but it predates this diff and is outside the range.
No mechanical gate catches this: the enforcement scan indexes the per-name `gates` map as one key.

### [LOW] Aliased or anchored lints lists are mishandled

**Location:** `internal/gateslot/reinterpret.go#AddCommentsLintToBurlerFix`

**Issue:** `mappingValue` returns the raw value node, so an alias has Kind `yaml.AliasNode`.
The `entry.Kind != yaml.MappingNode` and `lints.Kind != yaml.SequenceNode` checks then return early, and that hub keeps its tuned list without `comments`.
When the code-burler-fix list itself carries an anchor that another gate key aliases, the append changes the shared node, so the aliasing key gains `comments` too.
The task does not ask for that.
This hub's own file writes the entry inline, at `_bolt/_lym/config/gate.yaml:69`, so the shape is rare.
That is why the severity is LOW.

### [NIT] A null lints value is not carried across

**Location:** `internal/gateslot/reinterpret.go#AddCommentsLintToBurlerFix`

**Issue:** `fillMapping` leaves a present key alone, so `lints: ~` stays null after the template fill and decodes to no lints.
The rewrite carries `lints: []` across but returns early on the null shape, and the doc comment covers only an absent key.

## Rejected

- The fixer's call lints from a different base than the verify gate: not a defect. `runKeyLints` runs at `internal/gatecli/run.go:315` for every call with `--gate` set, whether or not `--tier` or package targets are given, and at `run.go:105` on a hub with no tier. It lints from `branchLintBase`, the merge base, which covers every line the verify gate's round form lints from its latest pass or that same merge base, with the same `CommentLintExtensions`.
- The template entry with no lints key may not reach a hub entry that lacks lints: not a defect. `gates` is a per-name map and no open map (`ConfigOpenMaps`), so `yamlengine.fillMapping` descends into `gates.code-burler-fix` and fills `lints` from the template. A file with no such entry takes the template entry whole. The local layer is closed to every gate key, so no overlay can hold the list.
- A rerun could undo an operator's later removal: not a defect. `applyReinterpretations` writes the board marker once and skips the change while it exists, and `MarkReinterpretationsOnFirstWrite` marks a fresh board.
- The `docs/*-hub.md` gate-key blocks still show `code-burler-fix` with no lints: not made wrong. They already list `card` without its template lints, and a hub that copies them keeps the template's lints through the fill.
- `darn-write` has the same gap: out of scope. The goal names only the code-burler-fix gate, and the change description says why it is left out.
- The Root-Cause trailer matches the code: the template entry listed no lints, and this hub's tuned entry at `_bolt/_lym/config/gate.yaml:69` holds `lints: [tiers]`. The summary's claim that reconcile rewrites it to `[tiers, comments]` holds for that inline shape.
- The `one-way` / `gate` merge-danger call matches the diff: a marker-guarded rewrite of the hub gate.yaml, read the same way by older binaries.
