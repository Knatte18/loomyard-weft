---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed wording, a hub whose language is not Python, overstates which hubs refuse Python: a launch with no gate hub file gets the zero language row and no foreign-script row. Every text now says a hub whose gate.scoper names a row other than python."
  - id: F4
    disposition: disputed
    ground: premise false
    rebuttal: "A scoper of the wrong YAML type never reaches the fallback's struct decode. configengine.Load itself refuses it with `missing keys: scoper`, in the full load and in the fallback's own call, so the launch is refused before and after any change to the struct field. The earlier refuse-list reader made the same configengine.Load call and returned the same load error, so this change removed no tolerance. The proposed test row was built and failed with that error; the proposed change and the row were then reverted."
    evidence:
      - internal/configengine/config.go:284
      - internal/configengine/config.go:289
      - internal/gateslot/launchguards.go:41
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Parse does not refuse a shared script interpreter. The foreign-script row instead subtracts the hub's own row's interpreters from every listed one, which resolves the premise and still lets a later row share a command such as node."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## What changed

Commits `d199eff59` and `0a7ec6122`. Nothing was pushed.

- **F1.** The unrowed list is the `unrowed_script_interpreters` key of `internal/langtable/languages.yaml`, checked by `Parse` and read through `Table.UnrowedScriptInterpreters`.
- **F2.** `shellguard.Rows` takes the language table, and each production caller passes the shipped one.
- **F3.** Reworded the python refusal, the `deny_python` template comment, `docs/overview.md`, the `lym config` long help, and the package docs of `shellguard` and `languageconfig`.
- **F5.** `_lym/landing/summary.md` is marked `one-way` and its design decisions match the code; `lym loom validate-description` passes.
- **F7.** `foreignScriptInterpreters` leaves out every interpreter the hub's row lists, and lists each other one once.
- **F8.** `docs/overview.md` names the foreign-script row among the Codex engine's rows.
- **F9.** Added autonomous and interactive rows to the Codex installed-rows table, and an interactive assertion to the Claude deny notice test.
- **Follow-ons.** Updated the `shellguard.Rows` callers in tests and `internal/shuttleengine/claudeengine/testdata/settings-golden.json`, which holds the python refusal text.

### Red-checks

Each failed with its code broken and passed once restored.

- `TestParse_RefusesAMalformedTable`, the unrowed-interpreter row: `Parse() error = <nil>`.
- `TestRows_PatternsDenyAndAllow`, the claiming-hub and python-hub rows: with the own-row subtraction removed, `ruby x.rb` and `python3 x.py` were denied.
- `TestRows_PatternsDenyAndAllow`, the no-foreign-interpreter table: with the empty-list guard removed, it panicked with `index out of range [-1]`.
- `TestInstalledGuards_CoverEveryRow/InteractiveInAGoHub`: with the Codex switch always true, `foreign-script` was installed.
- `TestBuildDenyNotice_SentenceContent`: with the Claude switches always true, an interactive run had the row installed and announced.

### Gate

The last `lym gate test --guards` call over the changed packages passed before the second commit.

A separate `--tier tier1` call over them ran 5568 tests with none failed, and exited 1 on a budget finding:
`cmd/lym` measured 46.7 CPU seconds where a baseline of 12.4 allows 19.6.
The hub's run logs of 2026-12-18 already hold `cmd/lym` tier1 CPU findings, so these commits did not start it.
The baseline was not raised.

## Self-check

- fix-code-correctness 1 and fix-proposal 1 (merged), LOW, empty or one-entry interpreter list panics or renders broken text: fixed. No row is added for an empty list, and one entry is listed alone.
- fix-code-correctness 2 and fix-proposal 2 (merged), LOW, the python wording overstates which hubs refuse Python: fixed with own wording, as under F3.
- fix-proposal 3, LOW, the shared-interpreter refusal blocks a later row: fixed with own change, as under F7.
- fix-code-consistency 1, LOW, the foreign-script paragraph of `internal/shellguard/doc.go` is stale: fixed.
- fix-code-consistency 2, LOW, its python paragraph omits that the switch lifts that row alone: fixed.
- fix-code-consistency 3, LOW, `internal/languageconfig/doc.go` omits the same: fixed.

Every fork returned a report.

## Disputed

- **F4**, premise false. `internal/configengine/config.go:284` computes the template keys a merged stack lacks, and `:289` refuses on them.
  A list or map under `scoper` counts as a missing `scoper`.
  `internal/gateslot/launchguards.go:41` makes that call in the fallback and returns the load error when it fails.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
