```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens). The record has no `Added after Discussion` entries.

**Changes to decisions**

| Change | Traces to |
|---|---|
| C1. `DropSkipFileArguments`, its ID and helpers (`internal/driftengine/reinterpret.go`) | G1, G2, G3 |
| C2. Drift row's `Reinterpretations` entry (`internal/configreg/configreg.go:171`) | G1, G2 |
| C3. `TestDropSkipFileArguments` | Forced by C1 |
| C4. `TestModules_DriftRegistersSkipFileRetiredReinterpretation` | Forced by C2 |
| C5. `internal/driftengine/doc.go` paragraph | Forced by C1 |
| C6. Trial report preamble and index entry (`docs/research`) | Forced by C1, under PATTERN-research-preamble |

No change is unrequested scope.

**Decisions to changes**

| Goal point | Built by |
|---|---|
| G1. Lym's own reconcile repairs the hub, as a registered reinterpretation | C1, C2; the existing walk applies it once per hub |
| G2. The hub's orch is told what was rewritten | C1's `rewrote` lines, mailed by the existing `notifyReinterpretations` |
| G3. A command whose use cannot be removed safely is flagged and left as it is | C1, in part: see findings 1 and 2 |
| G4. The `internal/driftengine` refusal stays | No change needed; `refuseSkipFilePlaceholder` and its callers are untouched |

**Findings**

1. **MEDIUM, design**, `internal/driftengine/reinterpret.go:30` (long-option branch of `skipFileArgument`)
   - Summary: `--name {skip_file}` is always removed as an option and its value, though the command text cannot show whether `--name` takes a value. For a valueless switch before a positional placeholder, such as `run --verbose {skip_file} {baseline_dir}`, the rewrite drops `--verbose` too and reports a clean rewrite. G3 asks for such a use to be flagged and left.
   - Evidence: the regex at `reinterpret.go:28-31`. `_lym/landing/summary.md`, `## Design decisions`, admits the case: "A boolean flag followed by a positional `{skip_file}` would also be removed; no known hub command has that shape."
   - The trial's `--skip-file {skip_file}` must still be removed, since G1 names it.

2. **LOW, design**, `internal/driftengine/reinterpret.go:63-75`
   - Summary: a command holding both a removable and an unremovable use is rewritten in part and also flagged. G3 says a command with an unsafe use is "flagged to the orch and left as it is".
   - Evidence: `command.Value = kept` runs before the leftover check. The row `RemovedAndFlaggedInOneCommand` (`internal/driftengine/reinterpret_test.go:68-69`) pins the partial rewrite.
   - Effect is small: the command is refused before and after, and the flag names the remaining use.

**Tool calls:** none. No throwaway repository was created.
