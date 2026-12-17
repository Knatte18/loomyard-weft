# Hub reconcile removes retired {skip_file} arguments from drift commands

Drift no longer renders the `{skip_file}` placeholder, and a run refuses to execute a capture or compare command that holds it.
A hub whose `drift.yaml` still passed it halted at Preflight, and the repair was a hand-written hub-wide config write.
No reconcile step removed a long option's `{skip_file}` value,
and the step that removed the `-e` and `--env` forms had been deleted.

The `drift` module now registers the reinterpretation `drift-skip-file-retired`.
The hub walk applies it once per hub to `drift.capture.command` and `drift.compare.command`,
and mails the hub's orch what it rewrote and what it flagged.
The run-time refusal is unchanged.

## Design decisions

- Removed: a variable assignment (`-e NAME={skip_file}`, `--env NAME={skip_file}`, `--env=NAME={skip_file}`),
  and a long option written `--name={skip_file}`, quoted or not.
- The space-separated form `--name {skip_file}` is removed only when the option's name contains a form of "skip file".
  Any other option there may be a switch that takes no value, so the use is flagged.
- A command with any use that cannot be removed is flagged and left whole, its removable arguments included.
  This includes a positional use and an argument that ends a quoted shell string, such as `sh -c 'run -e A={skip_file}'`.
  The other command in the same file is still rewritten.
- The flagged line's suggested repair sets `<step>.command` alone, so the step's other keys, such as `dir` and `env`, stay.
- A file with a rewrite is re-encoded from its parsed YAML.

The registration tests in `configreg` are folded into one table.

## To check by hand

- The reinterpretation was not run against a real hub's `drift.yaml`; its tests feed it YAML bytes.
- The suggested repair in a flagged line (`internal/driftengine/reinterpret.go`, `DropSkipFileArguments`)
  was not run against a step that declares `dir` or `env`.
- Long-option removal (`internal/driftengine/reinterpret.go`, `skipFileArgument`) decides by name alone in the spaced form.
  A valueless switch whose name contains "skip file", placed before a positional `{skip_file}`, would be removed with it.

## Merge danger

**Door:** one-way
**Blast radius:** drift
