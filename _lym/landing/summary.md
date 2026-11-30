# Let a config set write text over a boolean or number template value

`lym config beam --set autonomy=unattended` was refused with ``cannot decode !!str `unattended` as a !!bool``,
so the `unattended` level could not be set with that verb.
The loaders already accept the level.
The fault was in the write: `autonomy` is `false` in the `beam.yaml` template,
and `yamlengine` kept that `!!bool` tag on the new value, producing `autonomy: !!bool unattended`.
The check that loads the config after a write then rolled it back.

The fix is in `internal/yamlengine`, in `SetValues` and `SetSparse`,
so it covers every config module except one whose spec sets `JSONEntries`, which writes through `SetEntries`.
Text set on a boolean or number leaf is now written as plain text, and the module's loader decides whether it takes it.

## Design decisions

`SetValues` and `SetSparse` start from different tags for a set scalar leaf:

- `SetSparse` always starts from the template's tag, whatever the file holds.
  A fraction set over a fraction on an integer template key is therefore written under `!!int` and refused at load.
- `SetValues` starts from the tag of the node already in the file,
  so a key the file holds as a fraction can be set to another fraction.
  When the file holds text at the key, the template's tag decides again,
  so `autonomy=false` set over `unattended` is written as a boolean.
  Under a per-name entry the template lacks, that tag comes from the matching template entry.
  A null or list template node gives no tag.

Both then apply the same rules to that starting tag, outside the scalar-or-list open maps, the first that fits winning:

- A value spelling a null (`~`, `null`, `Null`, `NULL`) is written as a null, even on a string leaf.
- An empty value keeps the tag.
- Over a null tag, any other value takes the tag its own text resolves to.
- A tag that can decode the value stays, so a number set on a string key is still a string.
- A YAML 1.1 boolean spelling (`yes`, `off` and the like) on a boolean tag keeps that tag and is still refused.
  Written as plain text, a decode into a Go `bool` and a decode into `any` would read it differently.
- A value of another non-text scalar type keeps the tag, so `max_runs=1.5` is still refused at load
  rather than read as a different number.
- Anything else is written as text.

The `beam.yaml` template's existing caveat still applies:
set `unattended` only once every machine sharing the config runs a build that knows the level.

## Merge danger

**Door:** two-way
**Blast radius:** config
