# Write config files atomically; a farm listener ignores an empty config

`configengine` wrote layer files in place with `os.WriteFile`, which truncates the file before it writes.
The loader fills keys missing from the stack with the template's values, so a reader loading a layer in that window read template defaults.
For `gate.yaml` that means `gate.farm.enabled` false: a farm listener rereading the config during a `lym config gate --set` drained, and gate calls that followed ran locally with no farm connected.

## Changes

- **`internal/configengine`**: `Set`, `Unset`, the base scaffold and the `Edit` restores now write through `fsx.AtomicWriteBytes`.
  Each writes a temp file in the target's directory and renames it over the target, so a reader sees either the old file or the new one, never a truncated one.
  The package doc and `set.go`'s header state this.
- **`internal/gatecli`** (`lym gate farm listen`): the drain check's config reread moved into `rereadListenerConfig`.
  An empty or whitespace-only gate config file now counts as unreadable, and the listener keeps the config it last read.
  It already did that for a file that fails to load, and the drain check still keeps the last token when the token file can't be read.
  A comment-only file still loads normally, since a sparse hub base can legitimately hold only its header.

## Design decisions

- `fsx.AtomicWriteBytes` is the writer `configcli` and `hubreconcile` already use for config files, so every config writer now replaces files the same way.
  Its temp file is created with mode 0600, so a file `configengine` writes now gets 0600 in place of 0644.
  This matches what those other writers already leave.
- The empty-file guard sits in the listener's reread, not in `gateslot.LoadConfig`.
  A gate call that loads an empty hub file still gets the template, as it did before.
  The listener is the only reader whose reaction to template defaults, a drain, outlasts the read.
- An editor's own save in `lym config <module>` (without `--set`) is still the editor's write, which this change does not control.
  The listener's empty-file guard covers the truncation that save can show.

## Tests

- `TestSet` now checks, for every row that writes over an existing file, that the file is replaced: a new inode, not the old one rewritten.
  On the old code every such row fails this check.
- `TestRereadListenerConfig` covers a readable file being read, and an empty, whitespace-only or unparseable file keeping the last config.

## Merge danger

**Door:** two-way
**Blast radius:** config
