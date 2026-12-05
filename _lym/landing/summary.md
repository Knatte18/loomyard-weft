# Fix old-layout hub refusals, rewritten tags and flat run profiles

A hub of the old layout, with a `_board` directory beside its pairs and no `_bolt` checkout,
was told to run `config reconcile`, which cannot repair it.
The way out, `fabric clone --reset`, could refuse over local tags that origin held under rewritten commits.
A fresh clone could then keep a `profiles.yaml` in the old flat shape, which does not load.

## What changes

- **Config loads in an old-layout hub** that find no base file now name the layout
  and the way forward: a `fabric clone --reset` that replaces the hub, or a move aside and a fresh clone.
- **`fabric reconcile` in such a hub** now calls it the old layout
  instead of a clone that stopped before making `_bolt`.
- **`fabric clone --reset` and tags:** a local tag counts as pushed
  when origin holds a tag of the same name whose commit records the same tree.
- **Flat run profiles:** a new one-time reinterpretation, `profiles-per-recipe-blocks`,
  replaces a flat profile the template names with the template's profile, dropping its old settings, and flags it.
  A flat profile the template does not name, or one written through an alias, a merge key or a YAML anchor,
  is flagged with its hand fix and left as it is.
  So is a profile that mixes recipe blocks with a block that is no mapping.

## Design decisions

- `configengine.Dirs` gains a `NoBoard` field: the caller states why there is no board directory and what to do,
  and `configengine` only repeats it.
  `fabricengine.ConfigDirs` fills it for an old-layout hub alone; other board-less cases keep their message.
- The clone named by a config-load refusal never carries `--discard-work`, since building that text reads no work of the hub.
  The clone's own refusal names any work it would lose.
- The old layout is recognized only to name a way forward; nothing reads or migrates it.
- The tree comparison covers the tagged commit's tree only.
  A tag that passes it is no longer a starting point of the unpushed-commit count,
  so history reachable only through that tag, commit messages included, is lost on a reset.
- To compare trees, the dirtiness check fetches the origin commits the local store lacks.
  The fetch passes `--refmap=` and `--no-tags`, so it writes no branch, remote-tracking ref or tag.
  If a fetch or a tree read fails, the tag still counts as work.
- Old flat settings are not translated into per-recipe blocks, since most of the old keys no longer exist under those names.
- `profiles-per-recipe-blocks` is registered first, so the later profile reinterpretations read per-recipe blocks.
  Like them it runs once per hub, and a profile it only flags keeps the file from loading until fixed by hand.

## Merge danger

**Door:** one-way
**Blast radius:** hub
