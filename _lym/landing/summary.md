# Switch the source format step with gate.format; remove lym loom fmt

A run formats the source files its branch changed, before each verify gate and once a build row is done,
and commits the rewrite (`internal/sourceformat`).
Not every hub wants that, so the step now has a config switch.
The on-demand formatter verb `lym loom fmt` is removed, which leaves the switch as the one control over formatting.

## What changes

- **`gate.format`** is a new boolean in `gate.yaml`, `true` in the template.
  `false` turns the format step off: neither a verify gate's arrival nor a finished build row formats anything,
  and no formatting commit is made.
  Everything else about the gates is unchanged.
  The key is set with `lym config gate --set format=false`, and the template line documents it.
  It is a cross-pair key, since the formatting commit it switches lands with the change.
- **The key is read at each run of the step.**
  `switchedByGateFormat` in `internal/loomcli/formatstep.go` loads the gate config at every call,
  so a change to the key reaches a running row's next arrival.
  A hub with no `gate.yaml`, or one without the key, still formats.
  A gate config that does not load formats nothing: the row goes on, and the load error is logged as a warning.
- **`lym loom fmt` is removed**, with its code, tests, special cases in verb arming and docs.
  It formatted Go alone, sat under `loom`, and no agent instructions in the repository name it.
  A file is formatted by hand with the language's own tool, such as `gofmt` or `ruff format`.
  `sourceformat.InProcess`, which only the verb called, goes with it;
  the in-process `go-format` kind the format step uses stays.
  The format step's wiring, `formatStepOf`, moves from `fmtverb.go` to `formatstep.go`.

## Design decisions

- The switch wraps the step's closure in `loomcli`, so `sourceformat.Step` reads no config.
- An absent gate config keeps formatting on, matching the template default, rather than reading the zero value as off.

## Docs

`docs/languages.md` and the `internal/sourceformat` entry of `docs/overview.md` name the key where they describe the step,
and the `internal/gateslot` and `internal/loomcli` package docs cover it.
`docs/overview.md`'s list of `loom` verbs and `pattern/PATTERN-cwd-resolution.md` no longer name the removed verb.

## Tests

- `TestLoadConfig` gains a row for `format: false`, and the expected template defaults carry `Format: true`.
- `TestSwitchedByGateFormat` covers the switch:
  no gate config and the default both run the step, `format: false` runs none,
  and a refused config runs none and returns the error.
- The verb's tests are removed, and the records-sibling arming test drives `lint-comments` alone.

## Merge danger

**Door:** two-way
**Blast radius:** gate
