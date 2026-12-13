# Switch the source format step with gate.format; remove lym loom fmt

A run formats the source files its branch changed, before each verify gate and once a build row is done, and commits the rewrite (`internal/sourceformat`).
Not every hub wants that, so the step now sits behind a config switch.
The on-demand formatter verb `lym loom fmt` goes: the switch is the one control over formatting.

## What changes

- **`gate.format`**, a boolean in `gate.yaml`, `true` in the template.
  `false` turns the format step off: neither a verify gate's arrival nor a finished build row formats anything,
  and no formatting commit is made.
  Everything else about the gates is unchanged.
  The key is set with `lym config gate --set format=false`, and the template line documents it.
  It is a cross-pair key, since the formatting commit it switches lands with the change.
- **Read at each run of the step.**
  `switchedByGateFormat` in `internal/loomcli/formatstep.go` loads the gate config at every call,
  so a change to the key reaches a running row's next arrival.
  A hub with no `gate.yaml` still formats, since the key is on by default.
  A gate config that does not load formats nothing and returns the load error, which the format-step wrapper logs;
  the gate that follows meets the same refusal.
- **`lym loom fmt` is removed**, with its verb code, tests, arming exceptions and docs.
  It formatted Go alone, from under `loom`, and nothing in the repository's agent instructions names it any more.
  A file is formatted by hand with the language's own tool, such as `gofmt` or `ruff format`.
  `sourceformat.InProcess`, whose only caller was the verb, goes with it;
  the in-process `go-format` kind the format step uses stays.
  The format step's wiring, `formatStepOf`, moves from `fmtverb.go` to `formatstep.go`.

## Design decisions

- The switch wraps the step closure in `loomcli` rather than living in `sourceformat`.
  `sourceformat.Step` stays a pure "format these files" step, and the config read sits beside the other told gate-config sources the wiring builds.
- An absent gate config keeps formatting on, matching the template default, rather than reading the zero value as off.

## Docs

`docs/languages.md` and the `internal/sourceformat` row of `docs/overview.md` name the key where they describe the step.
The `internal/gateslot` and `internal/loomcli` package docs cover the key and the step.
`docs/overview.md`'s loom verb list and `pattern/PATTERN-cwd-resolution.md` no longer name the verb.

## Tests

- `TestLoadConfig` gains a row for `format: false`, and the template defaults now carry `Format: true`.
- `TestSwitchedByGateFormat` covers the switch: no gate config and the default both run the step, `format: false` runs none, and a refused config runs none and returns the error.
- The verb's tests are removed, and the records-sibling arming test now drives `lint-comments` alone.

## Merge danger

**Door:** two-way
**Blast radius:** gate
