# A config --set drops a template tag that cannot decode the value

`lym config beam --set autonomy=unattended` was refused in every hub with
"the beam config would not load after this write: unmarshal beam config: yaml: cannot decode !!str `unattended` as a !!bool".
No Go type decodes `beam.autonomy` as a boolean: `dobbyengine.Config` has no autonomy field,
and the per-task check takes `false`, `true` or `unattended`.
The fault was in the write itself.

## Cause

A `--set` writes each scalar under the tag of the template's leaf for that key, so that `--set name=81` on a string key stays the string `"81"`.
`beam.autonomy`'s template value is the boolean `false`,
so `--set autonomy=unattended` wrote `autonomy: !!bool unattended`.
The explicit `!!bool` tag makes every decode of the file fail, the write check's included, so the write was rolled back.

## Change

- `internal/yamlengine/set.go`: `scalarSetTag` keeps the template leaf's tag only when that tag decodes the value.
  A value the tag cannot decode takes the tag its own text resolves to,
  so `unattended` is written as `autonomy: unattended` and loads as text.
  A boolean or number on its own typed key, a number on a string key and a spelled null behave as before.
  The rule covers both write paths, the full base file and the sparse layer files, since both take their tag from `scalarSetTag`.
- The doc comments of `SetValues` and `SetSparse` state the new rule.

## Design decisions

- The fix is in the tag choice rather than in a beam-specific loader.
  It holds for any key whose template type is narrower than the values it takes,
  and a value no key takes is still refused: an integer key set to `abc` is now written as the string `abc`,
  which the module's loader refuses as before, with a plain unmarshal error in place of the tag error.

## Tests

- `TestSetSparse` gains a row: text set on a boolean template leaf is written as `squash: unattended`.
  On the old code it is written `squash: !!bool unattended`.
- `TestDispatchSet` gains a row driving `--set autonomy=unattended` on the beam module in a hub worktree.
  It asserts a success envelope, which the beam loader's write check gates, and that the worktree's `beam.yaml` decodes `autonomy` to the string `unattended`.
  The table takes a module per row for it; the other rows keep loom.

## Merge danger

**Door:** two-way
**Blast radius:** config
