---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/driftengine/reinterpret.go:31
    summary: "The space-separated long-option form removes any `--name {skip_file}`, so a valueless switch before a positional placeholder is dropped with it and never flagged"
    fix: "In internal/driftengine/reinterpret.go, split the long-option branch of `skipFileArgument` in two. Keep the equals form for any option name: `--[A-Za-z0-9][\\w-]*=` followed by eitherQuoted(skipFileValue). Take the whitespace form only for an option whose name says it takes a skip file: `--[\\w-]*skip[-_]?file[\\w-]*\\s+` followed by eitherQuoted(skipFileValue). Any other `--name {skip_file}` then stays and is flagged by the existing leftover check. This also closes the repeat loop's case `run --rm -e A={skip_file} {skip_file} {baseline_dir}`, where pass two takes `--rm {skip_file}` as a pair. Update the comments of `skipFileArgument` and `DropSkipFileArguments` and the paragraph in internal/driftengine/doc.go to name the narrower form. Add one row to TestDropSkipFileArguments: `run --verbose {skip_file} {baseline_dir}` stays as it is and is flagged under drift.capture.command. In _lym/landing/summary.md, replace the design decision on long options, which says a boolean flag would also be removed, with the narrower rule."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/driftengine/reinterpret.go:72
    summary: "The flagged line's way forward sets the whole step, so an orch that follows it as written loses the step's dir and env"
    fix: "In the flagged line of `DropSkipFileArguments`, replace `lym config drift --set '%s={command: ..., timeout_min: N}'` with `lym config drift --set '%s.command=<the command without the placeholder>'`, keeping `step` as the argument and `from the prime` after it. The one-key form is accepted: drift's ConfigSpec gives both steps a shape, and setShapedValue in internal/yamlengine/set.go writes one key of a shaped step and leaves its other keys."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-scope
    location: internal/driftengine/reinterpret.go:63
    summary: "A command holding both a removable and an unremovable use is rewritten in part, while the goal asks that a command that cannot be repaired safely is flagged and left as it is"
    fix: "In the step loop of `DropSkipFileArguments`, after computing `kept`, test for the leftover first: when `kept` still contains skipFilePlaceholder, append the flagged line and continue without assigning command.Value or appending to rewrote; otherwise assign kept and append the rewrote line. In the flagged line drop the word `still`, since nothing was removed. Say in the function's doc comment that a command with any unremovable use is left whole. In TestDropSkipFileArguments, change the row RemovedAndFlaggedInOneCommand to expect the input command unchanged, no rewrote line and the flagged key, and rename it to AMixedCommandIsFlaggedAndLeftWhole. In _lym/landing/summary.md, change `a command both rewritten and flagged` to match. Unverified: that the changed row fails once the leftover test is removed; check it by running the row against the code before this change."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/driftengine/reinterpret.go:71
    summary: "The flagged line and the function doc say every drift run is refused, which is false for drift.compare under diff lines and for any step while drift is disabled"
    fix: "In the flagged line, replace `so every drift run is refused` with `so a drift run that executes it is refused`. In the doc comment of `DropSkipFileArguments`, replace `so a capture or compare command holding the placeholder is refused at every run` with `so a run refuses to execute a capture or compare command holding the placeholder`. CheckRetiredPlaceholders in internal/driftengine/config.go returns nil while drift is disabled and checks the compare only under DiffCommand. Correct the same claim in the first sentence of _lym/landing/summary.md."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:6
    summary: "The change description and the Root-Cause trailer say the deleted drift migration removed such arguments, but it removed only the -e and --env forms and flagged the trial's --skip-file form"
    fix: "In _lym/landing/summary.md line 6, say that no reconcile step ever removed a long option's `{skip_file}` value, and that the step that removed the variable form was deleted with the other one-off migrations. Put a corrected trailer on the new commit that carries this round's fixes, never by amending: `Root-Cause: no reconcile step ever removed a long option's {skip_file} value from a hub's drift commands, and the one that removed the -e and --env forms was deleted`. The evidence is internal/driftengine/diffmode.go at 3d3b48127^, whose pattern matches only -e and --env assignments and whose FlagDiffMode flags the rest."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: internal/configreg/configreg_test.go:239
    summary: "TestModules_DriftRegistersSkipFileRetiredReinterpretation is a third copy of the orch and loom registration tests, where the test-economy rule asks for one table-driven test"
    fix: "In internal/configreg/configreg_test.go, fold TestModules_OrchRegistersRemoteControlReinterpretation, TestModules_LoomRegistersCodeAutoAcceptReinterpretation and TestModules_DriftRegistersSkipFileRetiredReinterpretation into one table-driven test with the rows orch, loom and drift. Each row holds the module name and its literal ID and asserts exactly one entry, that ID and a non-nil Rewrite. Keep one testtiming:keep line naming the three rows' Reinterpretations entries. Unverified: that each row still fails once its module's Reinterpretations entry is dropped; check it by dropping the drift entry for one run."
---

# Round 1 review: the retired {skip_file} argument

The diff does what the board entry asks for the trial's command.
The drift module registers a reinterpretation, and the hub walk applies it once behind its marker.
Rewritten and flagged lines both reach the orch, a flag-only run included, and the run-time refusal is unchanged.
I ran both new tests through the gate and they pass.
I checked the edge forms with a Python port of the pattern and its loop.

### [MEDIUM] Any long option before the placeholder is removed as its option

**Location:** `internal/driftengine/reinterpret.go:31`

**Issue:** The command text does not show whether `--name` takes a value.
`cat --number {skip_file} {baseline_dir}` becomes `cat {baseline_dir}`: the switch is lost, the positional use is not flagged, and the orch's line does not name what went.
The goal asks for a use that cannot be removed safely to be flagged and left.
The repeat loop reaches the same fault by another route:
`run --rm -e A={skip_file} {skip_file} {baseline_dir}` loses `--rm`, since the first pass makes the two neighbours.
The change description admits the first shape and knows no hub that has it, which keeps this below BLOCKING.
The code-scope lens reported the same defect.

### [MEDIUM] The way forward drops the step's other keys

**Location:** `internal/driftengine/reinterpret.go:72`

**Issue:** `--set '<step>={command: ..., timeout_min: N}'` goes through `setWholeOpenMap`, which replaces the step's whole mapping.
A step with `dir` or `env` loses them when the orch follows the line as written.
A flagged step is always declared, and `template.yaml` documents the one-key form for a declared step.
The code-correctness lens reported the same defect.

### [LOW] A mixed command is rewritten in part

**Location:** `internal/driftengine/reinterpret.go:63`

**Issue:** `command.Value = kept` runs before the leftover check, so `run --skip-file {skip_file} {baseline_dir} {skip_file}` is both changed and flagged.
The goal says such a command is "flagged to the orch and left as it is".
The harm is small, since the command is refused before and after.

### [LOW] The flagged line overstates the refusal

**Location:** `internal/driftengine/reinterpret.go:71`

**Issue:** `CheckRetiredPlaceholders` skips a disabled drift config, and skips the compare unless `drift.diff` is `command`.
A flagged `drift.compare.command` under the default `diff: lines` therefore refuses no run.
The code-correctness lens reported the same defect.

### [LOW] The stated cause misreads the deleted migration

**Location:** `_lym/landing/summary.md:6`

**Issue:** The migration deleted in `3d3b48127` matched only `-e` and `--env` assignments.
It would have flagged the C# hub's `--skip-file {skip_file}`, not repaired it.
The trailer's main clause, that no registered reinterpretation removes the placeholder, is right; its account of the history is not.

### [LOW] A third copy of the registration test

**Location:** `internal/configreg/configreg_test.go:239`

**Issue:** The test repeats the bodies of the orch and loom registration tests with other literals.
The test-economy rule says many items of one kind share one table-driven test, never one test each.

## Rejected

- `-e`/`--env` after a tool where it assigns no variable, such as `grep -e A={skip_file}`: a `NAME=` value after `-e` is an environment assignment in every form the repository's history shows, and no plausible capture command greps for it.
- An argument inside a longer quoted string, or after `--`: the removal leaves the string and the separator whole, and the trial's own command has the argument after `--`.
- Backslash-continued lines, newline-separated commands and adjacent operators: each ported case kept its shell meaning, and a form such as `{skip_file};` does not match and is flagged.
- Re-encoding the YAML document: sibling rewrites encode the same way, and node comments survive.
- A step or command written through an alias: its anchor sits in the other step, whose node is rewritten or flagged, so the alias follows it.
- A flagged case lost once the marker is written: the mail goes once by design, and the Preflight refusal still names the way forward at each run that executes the command.
- The `docs/research` outcome text: the preamble and the index entry agree and match what the code does.
